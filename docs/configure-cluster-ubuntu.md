# Configure a cluster on Debian or Ubuntu

This tutorial describes how to install and configure three Percona XtraDB Cluster nodes
on Ubuntu 26.04 LTS servers, using the packages from Percona repositories.

* Node 1

    * Host name: `pxc1`

    * IP address: `192.168.70.61`

* Node 2

    * Host name: `pxc2`

    * IP address: `192.168.70.62`

* Node 3

    * Host name: `pxc3`

    * IP address: `192.168.70.63`

## Prerequisites

The procedure described in this tutorial requires the following:

* All three nodes have Ubuntu 26.04 LTS installed.

* The firewall on all nodes is configured to allow connecting
to ports 3306, 4444, 4567 and 4568. For example, if you use `ufw`:

    ```shell
    sudo ufw allow 3306,4444,4567,4568/tcp
    ```

* AppArmor on all nodes uses the profiles that Percona XtraDB Cluster installs. See [Enable AppArmor](apparmor.md) for profile adjustments.

Percona XtraDB Cluster {{vers}} creates the internal MySQL account [`mysql.pxc.internal.session`](glossary.md#mysqlpxcinternalsession), which the SST process uses to run the SQL needed for node synchronization.

During [SST](glossary.md#sst), that account creates the user `mysql.pxc.sst.user` on the donor node and assigns it the role [`mysql.pxc.sst.role`](glossary.md#mysqlpxcsstrole).

Percona XtraDB Cluster {{vers}} encrypts cluster traffic by default. For details, see [Encrypt PXC traffic](encrypt-traffic.md).

## Step 1. Install PXC

Install Percona XtraDB Cluster on all three nodes as described in [Installing Percona XtraDB Cluster on Debian or Ubuntu](apt.md#install-from-repository).

!!! note

    Debian/Ubuntu installation prompts for root password.
    Use a strong password and store it securely.
    After the packages have been installed,
    `mysqld` will start automatically.
    Stop `mysqld` on all three nodes using `sudo systemctl stop mysql`.

## Step 2. Configure the first node

Individual nodes should be configured to be able to bootstrap the cluster.
For more information about bootstrapping the cluster, see [Bootstrapping the First Node](bootstrap.md#bootstrap-the-first-node).

1. Make sure that the configuration file `/etc/mysql/mysql.conf.d/mysqld.cnf`
for the first node (`pxc1`) contains the following:

    ```{.text .no-copy}
    [mysqld]
    datadir=/var/lib/mysql
    user=mysql
    # Path to Galera library
    wsrep_provider=/usr/lib/galera4/libgalera_smm.so
    # Cluster connection URL contains the IPs of node#1, node#2 and node#3
    wsrep_cluster_address=gcomm://192.168.70.61,192.168.70.62,192.168.70.63
    # Using the MyISAM storage engine is not recommended
    default_storage_engine=InnoDB
    # This InnoDB autoincrement locking mode is a requirement for Galera
    innodb_autoinc_lock_mode=2
    # Node #1 address
    wsrep_node_address=192.168.70.61
    # SST method
    wsrep_sst_method=xtrabackup-v2
    # Cluster name
    wsrep_cluster_name=my_ubuntu_cluster
    ```

2. Start the first node (`pxc1`) with the following command:

    ```shell
    systemctl start mysql@bootstrap.service
    ```

    This command starts the first node and bootstraps the cluster.

3. After the first node has started,
check the cluster status with the following command:

    ```sql
    show status like 'wsrep%';
    ```

    The following output shows the cluster status:

    ??? example "Expected output"

        ```{.text .no-copy}
        +----------------------------+--------------------------------------+
        | Variable_name              | Value                                |
        +----------------------------+--------------------------------------+
        | wsrep_local_state_uuid     | 8e2f4d1a-7a3c-11f1-9b6e-52a1c4f0d3b7 |
        ...
        | wsrep_local_state          | 4                                    |
        | wsrep_local_state_comment  | Synced                               |
        ...
        | wsrep_cluster_size         | 1                                    |
        | wsrep_cluster_status       | Primary                              |
        | wsrep_connected            | ON                                   |
        ...
        | wsrep_ready                | ON                                   |
        +----------------------------+--------------------------------------+
        ```

    This output shows that the cluster has been successfully bootstrapped.

## Step 3. Configure the second node

1. Make sure that the configuration file `/etc/mysql/mysql.conf.d/mysqld.cnf`
on the second node (`pxc2`) contains the following:

    ```{.text .no-copy}
    [mysqld]
    datadir=/var/lib/mysql
    user=mysql
    # Path to Galera library
    wsrep_provider=/usr/lib/galera4/libgalera_smm.so
    # Cluster connection URL contains IPs of node#1, node#2 and node#3
    wsrep_cluster_address=gcomm://192.168.70.61,192.168.70.62,192.168.70.63
    # Using the MyISAM storage engine is not recommended
    default_storage_engine=InnoDB
    # This InnoDB autoincrement locking mode is a requirement for Galera
    innodb_autoinc_lock_mode=2
    # Node #2 address
    wsrep_node_address=192.168.70.62
    # SST method
    wsrep_sst_method=xtrabackup-v2
    # Cluster name
    wsrep_cluster_name=my_ubuntu_cluster
    ```

2. Start the second node (`pxc2`) with the following command:

    ```shell
    systemctl start mysql
    ```

3. After the server has started, the node receives SST automatically.
    Check the cluster status on both nodes.
    The following is an example of status from the second node (`pxc2`):

    ```sql
    show status like 'wsrep%';
    ```

    The following output shows that the new node has been successfully added to the cluster.

    ??? example "Expected output"

        ```{.text .no-copy}
        +----------------------------+--------------------------------------+
        | Variable_name              | Value                                |
        +----------------------------+--------------------------------------+
        | wsrep_local_state_uuid     | 8e2f4d1a-7a3c-11f1-9b6e-52a1c4f0d3b7 |
        ...
        | wsrep_local_state          | 4                                    |
        | wsrep_local_state_comment  | Synced                               |
        ...
        | wsrep_cluster_size         | 2                                    |
        | wsrep_cluster_status       | Primary                              |
        | wsrep_connected            | ON                                   |
        ...
        | wsrep_ready                | ON                                   |
        +----------------------------+--------------------------------------+
        ```

## Step 4. Configure the third node

1. Make sure that the MySQL configuration file `/etc/mysql/mysql.conf.d/mysqld.cnf`
on the third node (`pxc3`) contains the following:

    ```{.text .no-copy}
    [mysqld]
    datadir=/var/lib/mysql
    user=mysql
    # Path to Galera library
    wsrep_provider=/usr/lib/galera4/libgalera_smm.so
    # Cluster connection URL contains IPs of node#1, node#2 and node#3
    wsrep_cluster_address=gcomm://192.168.70.61,192.168.70.62,192.168.70.63
    # Using the MyISAM storage engine is not recommended
    default_storage_engine=InnoDB
    # This InnoDB autoincrement locking mode is a requirement for Galera
    innodb_autoinc_lock_mode=2
    # Node #3 address
    wsrep_node_address=192.168.70.63
    # Cluster name
    wsrep_cluster_name=my_ubuntu_cluster
    # SST method
    wsrep_sst_method=xtrabackup-v2
    ```

2. Start the third node (`pxc3`) with the following command:

    ```shell
    systemctl start mysql
    ```

3. After the server has started, the node receives SST automatically. Check the cluster status on all nodes. The following is an example of status from the third node (`pxc3`):

    ```sql
    show status like 'wsrep%';
    ```

    The following output confirms that the third node has joined the cluster.

    ??? example "Expected output"

        ```{.text .no-copy}
        +----------------------------+--------------------------------------+
        | Variable_name              | Value                                |
        +----------------------------+--------------------------------------+
        | wsrep_local_state_uuid     | 8e2f4d1a-7a3c-11f1-9b6e-52a1c4f0d3b7 |
        ...
        | wsrep_local_state          | 4                                    |
        | wsrep_local_state_comment  | Synced                               |
        ...
        | wsrep_cluster_size         | 3                                    |
        | wsrep_cluster_status       | Primary                              |
        | wsrep_connected            | ON                                   |
        ...
        | wsrep_ready                | ON                                   |
        +----------------------------+--------------------------------------+
        ```

## Test replication

To test replication, create a new database on the second node,
create a table for that database on the third node,
and add some records to the table on the first node.

1. Create a new database on the second node, `pxc2`:

    ```sql
    CREATE DATABASE percona;
    ```

    The following output confirms that a new database has been created:

    ??? example "Expected output"

        ```{.text .no-copy}
        Query OK, 1 row affected (0.01 sec)
        ```

2. Switch to a newly created database, `pxc3`:

    ```sql
    USE percona;
    ```

    The following output confirms that a database has been changed:

    ??? example "Expected output"

        ```{.text .no-copy}
        Database changed
        ```

3. Create a table on the third node:

    ```sql
    CREATE TABLE example (node_id INT PRIMARY KEY, node_name VARCHAR(30));
    ```

    The following output confirms that a table has been created:

    ??? example "Expected output"

        ```{.text .no-copy}
        Query OK, 0 rows affected (0.05 sec)
        ```

4. Insert records on the first node, `pxc1`:

    ```sql
    INSERT INTO percona.example VALUES (1, 'percona1');
    ```

    The following output confirms that the records have been inserted:

    ??? example "Expected output"

        ```{.text .no-copy}
        Query OK, 1 row affected (0.02 sec)
        ```

5. Retrieve all the rows from that table on the second node, `pxc2`:

    ```sql
    SELECT * FROM percona.example;
    ```

    The following output confirms that all the rows have been retrieved:

    ??? example "Expected output"

        ```{.text .no-copy}
        +---------+-----------+
        | node_id | node_name |
        +---------+-----------+
        |       1 | percona1  |
        +---------+-----------+
        1 row in set (0.00 sec)
        ```

    This procedure confirms that all nodes in the cluster are synchronized.

