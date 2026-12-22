# Secure the network

By default, anyone with access to your network can connect to any Percona XtraDB Cluster node
either as a client or as another node joining the cluster.
This could potentially let them query your data or get a complete copy of it.

In general, it is a good idea to disable all remote connections to Percona XtraDB Cluster nodes.
If you require clients or nodes from outside of your network to connect,
you can set up a VPN (virtual private network) for this purpose.

## Firewall configuration

A firewall can let you filter Percona XtraDB Cluster traffic
based on the clients and nodes that you trust.

By default, Percona XtraDB Cluster nodes use the following ports:

* 3306 is used for MySQL client connections and for [SST](glossary.md#sst) (State Snapshot Transfer) with the [clone method](clone-sst.md).

* 4444 is used for [SST](glossary.md#sst) via [Percona XtraBackup](xtrabackup-sst.md#percona-xtrabackup-sst-configuration).

* 4567 is used for write-set replication traffic (over TCP) and multicast replication (over TCP and UDP).

* 4568 is used for [IST](glossary.md#ist) (Incremental State Transfer).

Allow client connections on port 3306 from the hosts of your applications.
Allow connections on ports 4444, 4567, and 4568 only between cluster hosts:
the other Percona XtraDB Cluster nodes and every Galera Arbitrator (`garbd`) host.
Block these ports for every other host, including client and application hosts.
You can implement packet filtering using `iptables`, `firewalld`, `pf`,
or any other firewall of your choice.

!!! important "Restrict cluster ports to cluster hosts"

    Configure the firewall on every node and on every `garbd` host.
    Allow inbound and outbound traffic on ports 4444, 4567, and 4568
    only to and from the IP addresses of the other cluster hosts.
    Encryption of cluster traffic does not replace these rules.
    For dedicated cluster certificates, see [Use separate certificates for cluster and client traffic](separate-certificates.md).

### Use iptables

To restrict access to Percona XtraDB Cluster ports using `iptables`,
append rules to the `INPUT` and `OUTPUT` chains on the filter table.
Run the commands as root on each Percona XtraDB Cluster node.

The following example uses these addresses:

* This node: 192.168.0.11

* Other cluster nodes: 192.168.0.12 and 192.168.0.13

* `garbd` host: 192.168.0.14

* Application hosts: 192.168.1.0/24

On each node, set `SELF` to the IP address of the node, and list the IP addresses of all other cluster hosts in `PEERS`. A node also connects to its own address on the cluster ports, for example to the IST port after an SST. Allow the node's own address and the loopback interface, or the join stalls until the connection times out:

```shell
SELF="192.168.0.11"
PEERS="192.168.0.12 192.168.0.13 192.168.0.14"

# Loopback interface: allow all local traffic
iptables --append INPUT --in-interface lo --jump ACCEPT
iptables --append OUTPUT --out-interface lo --jump ACCEPT

# Cluster ports: allow traffic to and from this node and the other cluster hosts only
for peer in $SELF $PEERS; do
  iptables --append INPUT --protocol tcp --source "$peer" \
     --match multiport --dports 4444,4567,4568 --jump ACCEPT
  iptables --append OUTPUT --protocol tcp --destination "$peer" \
     --match multiport --dports 4444,4567,4568 --jump ACCEPT
done
iptables --append INPUT --protocol tcp \
   --match multiport --dports 4444,4567,4568 --jump DROP
iptables --append OUTPUT --protocol tcp \
   --match multiport --dports 4444,4567,4568 --jump DROP

# Client port: allow the application hosts only
iptables --append INPUT --protocol tcp --match tcp --dport 3306 \
   --source 192.168.1.0/24 --jump ACCEPT
iptables --append INPUT --protocol tcp --match tcp --dport 3306 --jump DROP
```

The commands produce the following results:

* Accept connections to ports 4444, 4567, and 4568 from this node and the other cluster hosts only.

* Allow this node to open connections to ports 4444, 4567, and 4568 on its own address and on the other cluster hosts only.

* Accept client connections to port 3306 from the application hosts only.

Port 4567 carries traffic in both directions. During a state transfer, the donor opens the connections to the joiner: SST on port 4444 and IST on port 4568.

If you use the [clone SST method](clone-sst.md), the joiner also connects to port 3306 on the donor. Add the other cluster nodes to the rule for port 3306:

```shell
for peer in $PEERS; do
  iptables --insert INPUT --protocol tcp --match tcp --dport 3306 \
     --source "$peer" --jump ACCEPT
done
```

On the `garbd` host, set `SELF` to the address of the `garbd` host, list the IP addresses of all nodes in `PEERS`, and run the same rules for port 4567. If you use `garbd` to receive backups, also allow connections from the nodes to the port of the receive script, which the `--sst` option of `garbd` sets.

!!! note

    * If you use multicast replication, add the same rules for UDP port 4567.

    * If you changed the default ports, use your ports in the rules. The group communication port comes from `wsrep_cluster_address` or `gmcast.listen_addr`. The IST port comes from `ist.recv_addr` and defaults to the group communication port plus one. The SST port comes from `wsrep_sst_receive_address`.

    * For IPv6 addresses, run the same rules with `ip6tables`.

### Restrict all outbound connections of mysqld

The rules in the previous section cover the default cluster ports only. To allow new outbound TCP connections from `mysqld` and the SST processes to the other cluster hosts only, on any port, add rules for the `mysql` operating system user:

```shell
for peer in $PEERS; do
  iptables --append OUTPUT --protocol tcp --destination "$peer" \
     --match owner --uid-owner mysql --jump ACCEPT
done
iptables --append OUTPUT ! --out-interface lo --protocol tcp \
   --match owner --uid-owner mysql \
   --match conntrack --ctstate NEW --jump DROP
```

These rules block every other outbound TCP connection that `mysqld` opens, for example to an asynchronous replication source, a Vault server for a keyring component, or an LDAP server. Add an `ACCEPT` rule for each such host before the `DROP` rule. Replies on client connections are not new connections, so the rules do not affect clients.

!!! note
    
    The changes that you make in `iptables` are not persistent unless you save the packet filtering state:

    ```shell
    service iptables save
    ```

    For distributions that use `systemd`,
    you need to save the current packet filtering rules
    to the path where `iptables` reads from when it starts.
    This path can vary by distribution,
    but it is usually in the `/etc` directory.
    For example:

    * `/etc/sysconfig/iptables`

    * `/etc/iptables/iptables.rules`

    Use `iptables-save` to update the file:

    ```shell
    iptables-save > /etc/sysconfig/iptables
    ```