# Use separate certificates for cluster and client traffic

With [`pxc_encrypt_cluster_traffic`](wsrep-system-index.md#pxc_encrypt_cluster_traffic) enabled, Percona XtraDB Cluster encrypts cluster traffic with the certificate files from the `ssl-ca`, `ssl-cert`, and `ssl-key` options in the `[mysqld]` section. MySQL uses the same files for client connections.

A node admits a peer to the cluster when the peer presents a certificate signed by the CA that the node trusts. The node does not check the name or the role in the certificate. When one Certificate Authority (CA) signs both node certificates and client certificates, every holder of a client certificate can connect to the cluster as a node.

To keep the two kinds of traffic apart, use two CAs:

| CA | Signs | Location of the files |
| --- | --- | --- |
| Cluster CA | One certificate for each node and one certificate for each Galera Arbitrator (`garbd`) | Cluster hosts only |
| SQL CA | One server certificate for each node, and client certificates for applications | Server keys on the nodes, client keys on the application hosts |

In this setup, the cluster CA secures write-set replication, Incremental State Transfer (IST), and State Snapshot Transfer (SST). The SQL CA secures client connections.

!!! important "Use the xtrabackup-v2 SST method"

    This setup applies to the `xtrabackup-v2` SST method, the default method. The [clone SST method](clone-sst.md) transfers data over a MySQL connection, so clone SST uses the MySQL TLS settings and the SQL CA, not the cluster CA.

## Certificate rules

Follow these rules for every certificate in the cluster CA:

* Use the cluster CA to sign node and `garbd` certificates only. Every certificate that the cluster CA signs grants full membership in the cluster.

* Keep the cluster CA private key off the cluster hosts, for example on an offline or administration host. The nodes need only the cluster CA certificate.

* Give each node and each `garbd` instance its own certificate. Galera and the SST script do not compare the Common Name (CN) with the host name, so you can choose any CN. Use a unique CN for each certificate and keep the CN different from the CN of the CA.

* Include both `serverAuth` and `clientAuth` in the cluster certificates if you set the extended key usage. Each node opens connections to other nodes and accepts connections from other nodes.

* Allow only the `mysql` operating system user to read the key files (mode `600`). Both `mysqld` and the SST script that `mysqld` starts read these files.

## Create the cluster certificates

Run the following steps on an offline or administration host, not on a cluster node.

1. Create the cluster CA key and certificate:

    ```bash
    openssl genrsa -out cluster-ca-key.pem 4096
    openssl req -x509 -new -key cluster-ca-key.pem -sha256 -days 3650 \
        -subj "/CN=pxc-cluster-ca" -out cluster-ca.pem
    ```

2. Create an extension file that sets the extended key usage:

    ```bash
    cat > cluster-ext.cnf <<'EXT'
    extendedKeyUsage = serverAuth, clientAuth
    EXT
    ```

3. Create the key and the certificate for the first node:

    ```bash
    openssl genrsa -out node1-key.pem 2048
    openssl req -new -key node1-key.pem -subj "/CN=pxc-node1" -out node1.csr
    openssl x509 -req -in node1.csr -CA cluster-ca.pem -CAkey cluster-ca-key.pem \
        -CAcreateserial -sha256 -days 365 -extfile cluster-ext.cnf \
        -out node1-cert.pem
    ```

    Repeat this step for every other node and for every `garbd` instance. Use a different CN and different file names each time, for example `pxc-node2` or `pxc-garbd`.

4. Verify each certificate against the cluster CA:

    ```bash
    openssl verify -CAfile cluster-ca.pem node1-cert.pem
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        node1-cert.pem: OK
        ```

    Before each transfer, the SST script runs two checks on the `[sst]` certificate. The script verifies the certificate against the CA, as in this step, and checks that the certificate matches its key. If either check fails, the SST stops.

## Create the SQL certificates

Create the SQL CA, one server certificate for each node, and the client certificates with a separate CA key. Do not reuse the cluster CA key. The server certificates need `serverAuth`, and the client certificates need `clientAuth`.

For the `openssl` commands, see [Generate keys and certificates manually](encrypt-traffic.md#generate-keys-and-certificates-manually).

## Deploy the certificates

Copy the files to each node over a secure channel, for example with `scp`. The examples on this page use two directories:

| Directory | Files |
| --- | --- |
| `/etc/mysql/cluster/` | `ca.pem` (the cluster CA certificate), `node-cert.pem`, and `node-key.pem` (the certificate and key of this node) |
| `/etc/mysql/sql/` | `ca.pem` (the SQL CA certificate), `server-cert.pem`, and `server-key.pem` |

Set the owner and the permissions on each node:

```bash
chown -R mysql:mysql /etc/mysql/cluster /etc/mysql/sql
chmod 600 /etc/mysql/cluster/node-key.pem /etc/mysql/sql/server-key.pem
```

Do not copy the cluster CA private key to any node.

## Configure the nodes

Add the following configuration to the configuration file of every node. Each node uses its own certificate and key files.

```ini
[mysqld]
# Client traffic: SQL CA
ssl-ca   = /etc/mysql/sql/ca.pem
ssl-cert = /etc/mysql/sql/server-cert.pem
ssl-key  = /etc/mysql/sql/server-key.pem
require_secure_transport = ON

# Set this value explicitly in this file
pxc-encrypt-cluster-traffic = OFF

# Write-set replication and IST: cluster CA
wsrep_provider_options = "socket.ssl_ca=/etc/mysql/cluster/ca.pem;socket.ssl_cert=/etc/mysql/cluster/node-cert.pem;socket.ssl_key=/etc/mysql/cluster/node-key.pem"

[sst]
# SST: cluster CA
encrypt  = 4
ssl-ca   = /etc/mysql/cluster/ca.pem
ssl-cert = /etc/mysql/cluster/node-cert.pem
ssl-key  = /etc/mysql/cluster/node-key.pem
```

If `wsrep_provider_options` already contains other options, add the `socket.ssl_*` options to the existing value, separated by semicolons.

!!! important "Cluster traffic stays encrypted"

    `pxc-encrypt-cluster-traffic = OFF` turns off only the automatic configuration that applies the `[mysqld]` certificates to cluster traffic. The `wsrep_provider_options` and `[sst]` settings encrypt cluster traffic with the cluster CA.

The configuration relies on the following behavior:

| Setting | Behavior |
| --- | --- |
| `pxc-encrypt-cluster-traffic = OFF` | The default value is `ON`. With `ON`, the server adds the `[mysqld]` certificates to the end of `wsrep_provider_options`, and these values replace your `socket.ssl_*` values. The SST script reads the value from the `[mysqld]` section of the configuration file only. Write the option as `pxc-encrypt-cluster-traffic = OFF` or `pxc_encrypt_cluster_traffic = OFF`. If the script does not find a value in this form, for example when you use `skip-pxc-encrypt-cluster-traffic` or set the option on the command line, the script treats the value as `ON` and uses the `[mysqld]` certificates for SST. |
| `[sst]` certificates | The SST script uses the `ssl-ca`, `ssl-cert`, and `ssl-key` values from the `[sst]` section. The script reads a value from the `[mysqld]` section only when the `[sst]` section does not set the value. |
| `socket.ssl_cert` and `socket.ssl_key` | Either option enables TLS in Galera. Set both options together, or the node does not start. Do not set `socket.ssl=no`, which turns TLS off. |
| `socket.ssl_ca` | Galera verifies the certificate of every peer against this CA and rejects a peer without a certificate. If you do not set `socket.ssl_ca`, Galera uses the certificate of the node as the CA, and connections between nodes with different certificates fail. |
| IST | IST uses the same Galera TLS settings. When `socket.ssl_key` is set, IST uses TLS. |
| `require_secure_transport = ON` | Standard MySQL setting. The server rejects TCP client connections that do not use TLS. |

Before you start the nodes, check the following requirements:

* Use `socat` as the SST stream tool, the default. The `nc` tool does not support `encrypt = 4`.

* Build `socat` with OpenSSL support on every node. Without OpenSSL support, the SST stops with an error. To check, run `socat -V` and look for `#define WITH_OPENSSL 1` in the output.

* Keep `encrypt = 4` in the `[sst]` section if you use a keyring component. The donor stops the SST when a keyring component is active and `encrypt` is `0`. At startup, the server logs a warning that asks you to enable `pxc_encrypt_cluster_traffic`. You can ignore this warning in this setup.

Galera reads the `socket.ssl_*` options only at startup, and `pxc_encrypt_cluster_traffic` is read-only. Restart every node to apply the configuration. Nodes that trust different CAs cannot connect to each other, so stop the cluster and start the cluster with the new configuration. To change the certificates without downtime, follow the procedure in [Upgrade certificates](encrypt-traffic.md#upgrade-certificates).

## Configure garbd

Give each `garbd` instance its own certificate from the cluster CA. Pass the certificate files in the Galera options:

```bash
garbd --group <CLUSTER_NAME> \
    --address gcomm://<NODE1_IP>,<NODE2_IP>,<NODE3_IP> \
    --options "socket.ssl_ca=/etc/garbd/ca.pem;socket.ssl_cert=/etc/garbd/garbd-cert.pem;socket.ssl_key=/etc/garbd/garbd-key.pem"
```

Replace `<CLUSTER_NAME>`, `<NODE1_IP>`, `<NODE2_IP>`, and `<NODE3_IP>` with values from your environment. When you pass `socket.ssl_key` or `socket.ssl_cert`, `garbd` enables TLS. If you run `garbd` as a service, set the same options in `GALERA_OPTIONS`. For more information, see [Set up Galera arbitrator](garbd-howto.md).

If you use `garbd` with the `--sst` and `--recv-script` options to receive backups, the donor connects to the receive script over TLS. The donor verifies the certificate of the receiver against the cluster CA. Configure the receive script with the `garbd` certificate and key, and with the cluster CA certificate.

## Configure the clients

Follow these rules for client hosts:

* Distribute only the SQL CA certificate to client hosts.

* Connect with `--ssl-ca=<path to the SQL CA certificate>` and `--ssl-mode=VERIFY_CA` or `--ssl-mode=VERIFY_IDENTITY`.

* Issue client certificates from the SQL CA only for accounts that require a certificate, for example accounts created with `REQUIRE X509` or `REQUIRE SUBJECT`.

* Keep every file that the cluster CA signs on the cluster hosts.

## Restrict network access

TLS does not replace network restrictions. Use a firewall to allow the SST port (4444), the group communication port (4567), and the IST port (4568) only between cluster hosts. For the firewall rules, see [Secure the network](secure-network.md).
