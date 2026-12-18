# How to set up a three-node cluster in EC2 environment

This manual assumes you are running three EC2 instances
with Red Hat Enterprise Linux 10 64-bit.

* `node1`: `10.93.46.58`

* `node2`: `10.93.46.59`

* `node3`: `10.93.46.60`

### Recommendations on launching EC2 instances

* Select [instance types :octicons-link-external-16:](https://aws.amazon.com/ec2/instance-types/) that support Enhanced Networking functionality. Good network performance critical for synchronous replication used in Percona XtraDB Cluster.

* When adding instance storage volumes, choose the ones with good I/O performance:

    * instances with NVMe are preferred

    * GP3 SSD volume types are preferred for IOPS and throughput that do not depend on volume size

    * IO2 volume types are for the cases where GP3 volumes are too slow

* Attach Elastic network interfaces with static IPs or assign Elastic IP addresses to your instances. Thereby IP addresses are preserved on instances in case of reboot or restart. This is required as each Percona XtraDB Cluster member includes the `wsrep_cluster_address` option in its configuration which points to other cluster members.

* Launch instances in different availability zones to avoid cluster downtime in case one of the zones experiences power loss or network connectivity issues.

    !!! admonition "See also"

        [Amazon EC2 Documentation :octicons-link-external-16:](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)

To set up Percona XtraDB Cluster:

1. Remove any existing Percona XtraDB Cluster or Percona Server for MySQL packages from older versions before installing.

2. Install Percona XtraDB Cluster with [Install on Red Hat Enterprise Linux](yum.md#install-from-percona-software-repository).

3. Create the data directory on all three nodes:

    ```shell
    sudo mkdir -p /mnt/data
    sudo chown mysql:mysql /mnt/data
    ```

    !!! note

        If SELinux is in `Enforcing` mode, adjust the policy for the custom data directory. For more information, see [Label a custom data directory](selinux.md#label-a-custom-data-directory).

    Initialize the data directory on the first node only. The second and third nodes receive their data through State Snapshot Transfer (SST):

    ```shell
    sudo mysqld --initialize --datadir=/mnt/data --user=mysql
    ```

    The command prints a line with the temporary password for `root@localhost`. Copy this password. If `log_error` is set in the configuration file, the line is in that log file:

    ```{.text .no-copy}
    2026-12-17T10:12:03.456789Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: <TEMPORARY_PASSWORD>
    ```

4. Open the ports 3306, 4444, 4567, and 4568 in the firewall on all nodes:

    ```shell
    sudo firewall-cmd --permanent --add-port={3306,4444,4567,4568}/tcp
    sudo firewall-cmd --reload
    ```

    !!! note

        Allow the same ports in the EC2 security group of each instance.

5. Create the `/etc/my.cnf` file on each node. Use the same content on all three nodes. Change only the `wsrep_node_name` value.

    Contents of the configuration file on the first node:

    ```{.text .no-copy}
    [mysqld]
    datadir=/mnt/data
    user=mysql
    wsrep_provider=/usr/lib64/galera4/libgalera_smm.so
    wsrep_cluster_address=gcomm://10.93.46.58,10.93.46.59,10.93.46.60
    wsrep_cluster_name=trimethylxanthine
    wsrep_sst_method=xtrabackup-v2
    wsrep_node_name=node1
    innodb_autoinc_lock_mode=2
    ```

    On the second node, set `wsrep_node_name` to the following value:

    ```{.text .no-copy}
    wsrep_node_name=node2
    ```

    On the third node, set `wsrep_node_name` to the following value:

    ```{.text .no-copy}
    wsrep_node_name=node3
    ```

6. Start and bootstrap Percona XtraDB Cluster on the first node:

    ```shell
    systemctl start mysql@bootstrap.service
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        ... [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '...'  socket: '/var/lib/mysql/mysql.sock'  port: 3306  Percona XtraDB Cluster (GPL), Release ..., Revision ..., WSREP: ...
        ```

7. Start the second and third nodes:

    ```shell
    sudo systemctl start mysql
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        ... [Note] [MY-000000] [WSREP] Flow-control interval: [173, 173]
        ... [Note] [MY-000000] [WSREP] Member 1.0 (node2) synced with group.
        ... [System] [MY-000000] [WSREP] Shifting JOINED -> SYNCED (TO: 2)
        ... [Note] [MY-000000] [WSREP] New cluster view: global state: 4827a206-876b-11e3-911c-3e6a77d54953:2, view# 7: Primary, number of nodes: 3, my index: 2, protocol version 4
        ... [Note] [MY-000000] [WSREP] SST complete, seqno: 2
        ... [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '...'  socket: '/var/lib/mysql/mysql.sock'  port: 3306  Percona XtraDB Cluster (GPL), Release ..., Revision ..., WSREP: ...
        ... [Note] [MY-000000] [WSREP] Synchronized with group, ready for connections
        ```

    When all nodes are in SYNCED state, your cluster is ready.

8. Connect to MySQL on the first node with the temporary password:

    ```shell
    mysql -u root -p
    ```

    Change the password for `root`. MySQL requires this change before any other statement:

    ```sql
    ALTER USER 'root'@'localhost' IDENTIFIED BY '<NEW_ROOT_PASSWORD>';
    ```

    Replace `<NEW_ROOT_PASSWORD>` with a strong password.

9. Connect to MySQL on any node with the password for `root`:

    ```shell
    mysql -u root -p
    ```

    Create a database:

    ```sql
    CREATE DATABASE hello_tom;
    ```

The new database will be propagated to all nodes.
