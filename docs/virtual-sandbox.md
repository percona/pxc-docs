# Set up a testing environment with ProxySQL

Configure Percona XtraDB Cluster (PXC) in a virtualized testing environment
based on ProxySQL. Use the `sysbench` benchmark tool to test the cluster.

Each PXC node runs on an Amazon Elastic Compute Cloud (EC2) instance.
The instances run Red Hat Enterprise Linux (RHEL) 10. This procedure documents a single RHEL 10 path.
To choose instance types, see the [EC2 cluster tutorial](set-up-3nodes-ec2.md).

Each of the three Percona XtraDB Cluster nodes is installed on a separate virtual machine. One
more virtual machine has ProxySQL. ProxySQL redirects requests to the nodes.

!!! admonition "Tip"

    Run ProxySQL on an application server instead of a dedicated server.
    This setup removes an extra network roundtrip.
    The load balancing layer in Percona XtraDB Cluster scales well with application servers.

1. Install Percona XtraDB Cluster on three cluster nodes, as described in [Configure on RHEL](configure-cluster-rhel.md#configure-a-cluster-on-red-hat-based-distributions).

2.  On the client node, install [ProxySQL](load-balance-proxysql.md#load-balance-with-proxysql) and `sysbench`.
    The `proxysql3` package comes from the Percona `proxysql` repository.
    The `sysbench` package comes from Extra Packages for Enterprise Linux (EPEL).

    ```shell
    sudo dnf -y install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
    sudo percona-release setup proxysql
    sudo dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
    sudo dnf -y install proxysql3 sysbench
    ```

3.  After all cluster nodes start, configure ProxySQL with the admin
    interface.

    !!! admonition "Tip"

        To connect to the ProxySQL admin interface, you need a ``mysql`` client.
        The default `admin` user connects only from the ProxySQL host.
        Install the client on Node 4 and connect locally.
        To connect from another node, add a second user to `admin-admin_credentials`.

    To connect to the admin interface, use the credentials, host name and port
    that the variables `admin-admin_credentials` and `admin-mysql_ifaces` define.
    See [Admin Variables :octicons-link-external-16:](https://proxysql.com/documentation/global-variables/admin-variables/).

    !!! warning

        Do not use default credentials in production!

    The following example shows how to connect to the ProxySQL admin interface
    with default credentials (assuming that ProxySQL IP is 192.168.70.74):

    ```shell
    mysql -u admin -padmin -h 127.0.0.1 -P 6032
    ```

    !!! note

        Some `mysql` 9.x clients do not include the `mysql_native_password` plugin.
        These clients cannot connect while ProxySQL announces `mysql_native_password`.
        Set `mysql-default_authentication_plugin` to `caching_sha2_password` in the ProxySQL configuration file.
        This setting requires ProxySQL 2.6.2 or higher and a TLS connection, for example `--ssl-mode=REQUIRED`.
        See [Connect with MySQL 9.x clients :octicons-link-external-16:](https://docs.percona.com/proxysql/mysql-9-authentication.html).

    ??? example "Expected output"

        ```{.text .no-copy}
        Welcome to the MySQL monitor.  Commands end with ; or \g.
        Your MySQL connection id is 2
        Server version: ... (ProxySQL Admin Module)
        ...
        Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
        mysql>
        ```

    To see the ProxySQL databases and tables use the `SHOW DATABASES` and
    `SHOW TABLES` commands:

    ```sql
    SHOW DATABASES;
    ```

    The following output shows the list of the ProxySQL databases:

    ??? example "Expected output"

        ```{.text .no-copy}
        +-----+---------------+-------------------------------------+
        | seq | name          | file                                |
        +-----+---------------+-------------------------------------+
        | 0   | main          |                                     |
        | 2   | disk          | /var/lib/proxysql/proxysql.db       |
        | 3   | stats         |                                     |
        | 4   | monitor       |                                     |
        | 5   | stats_history | /var/lib/proxysql/proxysql_stats.db |
        +-----+---------------+-------------------------------------+
        5 rows in set (0.00 sec)
        ```

    ```sql
    SHOW TABLES;
    ```

    The following output shows the list of tables:

    ??? example "Expected output"

        ```{.text .no-copy}
        +----------------------------------------------------+
        | tables                                             |
        +----------------------------------------------------+
        | coredump_filters                                   |
        | global_variables                                   |
        | mysql_aws_aurora_hostgroups                        |
        | mysql_collations                                   |
        | mysql_firewall_whitelist_rules                     |
        | mysql_firewall_whitelist_sqli_fingerprints         |
        | mysql_firewall_whitelist_users                     |
        | mysql_galera_hostgroups                            |
        | mysql_group_replication_hostgroups                 |
        | mysql_hostgroup_attributes                         |
        | mysql_query_rules                                  |
        | mysql_query_rules_fast_routing                     |
        | mysql_replication_hostgroups                       |
        | mysql_servers                                      |
        | mysql_servers_ssl_params                           |
        | mysql_users                                        |
        | pgsql_firewall_whitelist_rules                     |
        | pgsql_firewall_whitelist_sqli_fingerprints         |
        | pgsql_firewall_whitelist_users                     |
        | pgsql_hostgroup_attributes                         |
        | pgsql_ldap_mapping                                 |
        | pgsql_query_rules                                  |
        | pgsql_query_rules_fast_routing                     |
        | pgsql_replication_hostgroups                       |
        | pgsql_servers                                      |
        | pgsql_servers_ssl_params                           |
        | pgsql_users                                        |
        | proxysql_servers                                   |
        | restapi_routes                                     |
        | runtime_checksums_values                           |
        | runtime_coredump_filters                           |
        | runtime_global_variables                           |
        | runtime_mysql_aws_aurora_hostgroups                |
        | runtime_mysql_firewall_whitelist_rules             |
        | runtime_mysql_firewall_whitelist_sqli_fingerprints |
        | runtime_mysql_firewall_whitelist_users             |
        | runtime_mysql_galera_hostgroups                    |
        | runtime_mysql_group_replication_hostgroups         |
        | runtime_mysql_hostgroup_attributes                 |
        | runtime_mysql_query_rules                          |
        | runtime_mysql_query_rules_fast_routing             |
        | runtime_mysql_replication_hostgroups               |
        | runtime_mysql_servers                              |
        | runtime_mysql_servers_ssl_params                   |
        | runtime_mysql_users                                |
        | runtime_pgsql_firewall_whitelist_rules             |
        | runtime_pgsql_firewall_whitelist_sqli_fingerprints |
        | runtime_pgsql_firewall_whitelist_users             |
        | runtime_pgsql_hostgroup_attributes                 |
        | runtime_pgsql_ldap_mapping                         |
        | runtime_pgsql_query_rules                          |
        | runtime_pgsql_query_rules_fast_routing             |
        | runtime_pgsql_replication_hostgroups               |
        | runtime_pgsql_servers                              |
        | runtime_pgsql_servers_ssl_params                   |
        | runtime_pgsql_users                                |
        | runtime_proxysql_servers                           |
        | runtime_restapi_routes                             |
        | runtime_scheduler                                  |
        | scheduler                                          |
        +----------------------------------------------------+
        60 rows in set (0.00 sec)
        ```

    For more information about admin databases and tables, see [Admin Schemas :octicons-link-external-16:](https://proxysql.com/documentation/the-admin-schemas/)

    !!! note

        ProxySQL has 3 areas where the configuration can reside:

        * MEMORY (your current working place)

        * RUNTIME (the production settings)

        * DISK (durable configuration, saved inside an SQLITE database)

        When you change a parameter, you change it in MEMORY area.
        That is done by design to allow you to test the changes
        before pushing to production (RUNTIME), or saving them to disk.

### Adding cluster nodes to ProxySQL

To configure the backend Percona XtraDB Cluster nodes in ProxySQL, insert corresponding
records into the mysql_servers table.

```sql
INSERT INTO mysql_servers (hostname,hostgroup_id,port,weight) VALUES ('192.168.70.71',10,3306,1000);
INSERT INTO mysql_servers (hostname,hostgroup_id,port,weight) VALUES ('192.168.70.72',10,3306,1000);
INSERT INTO mysql_servers (hostname,hostgroup_id,port,weight) VALUES ('192.168.70.73',10,3306,1000);
```

ProxySQL 2.0 and higher support PXC natively. It uses the concept of _hostgroups_
(see the value of hostgroup_id in the mysql_servers table) to group cluster
nodes to balance the load in a cluster by routing different types of traffic to
different groups.

ProxySQL stores this information in the `[runtime_]mysql_galera_hostgroups` table.

**Columns of the `[runtime_]mysql_galera_hostgroups` table**

| Column name             | Description                                                                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| writer_hostgroup:       | The ID of the hostgroup that refers to the WRITER node                                                                                                                                              |
| backup_writer_hostgroup | The ID of the hostgroup that contains candidate WRITER servers                                                                                                                                      |
| reader_hostgroup        | The ID of the hostgroup that contains candidate READER servers                                                                                                                                      |
| offline_hostgroup       | The ID of the hostgroup that will eventually contain the WRITER node that will be put OFFLINE                                                                                                       |
| active                  | `1` (Yes) to indicate that this configuration should be used; `0` (No) - otherwise                                                                                                                 |
| max_writers             | The maximum number of WRITER nodes that must operate simultaneously. For most cases, a reasonable value is `1`. The value in this column may not exceed the total number of nodes.                  |
| writer_is_also_reader   | `1` (Yes) to keep the given node in both `reader_hostgroup` and `writer_hostgroup`. `0` (No) to remove the given node from `reader_hostgroup` if it already belongs to `writer_hostgroup`. `2` to keep only the nodes of `backup_writer_hostgroup` in `reader_hostgroup`.          |
| max_transactions_behind | As soon as the value of [`wsrep_local_recv_queue`](wsrep-status-index.md#wsrep_local_recv_queue) exceeds the number stored in this column the given node is set to `OFFLINE`. Set the value carefully based on the behaviour of the node. |
| comment                 | Helpful extra information about the given node                                                                                                                                                      |

Set the variable `mysql-server_version` to the version of your Percona XtraDB Cluster.
For Percona XtraDB Cluster {{vers}}, use the value {{vers}}:

```sql
UPDATE GLOBAL_VARIABLES
SET variable_value='9.7'
WHERE variable_name='mysql-server_version';
LOAD MYSQL SERVERS TO RUNTIME;
SAVE MYSQL SERVERS TO DISK;
```

Configure the hostgroups for the nodes in the `mysql_servers` table:

```sql
INSERT INTO mysql_galera_hostgroups (
writer_hostgroup, backup_writer_hostgroup, reader_hostgroup,
offline_hostgroup, active, max_writers, writer_is_also_reader,
max_transactions_behind)
VALUES (10, 12, 11, 13, 1, 1, 2, 100);
```

This command configures ProxySQL as follows:

* WRITER hostgroup: `10`

* READER hostgroup: `11`

* BACKUP WRITER hostgroup: `12`

* OFFLINE hostgroup: `13`

Set up ProxySQL query rules for read/write split using the mysql_query_rules
table:

```sql
INSERT INTO mysql_query_rules (
username,destination_hostgroup,active,match_digest,apply)
VALUES ('appuser',10,1,'^SELECT.*FOR UPDATE',1);
INSERT INTO mysql_query_rules (
username,destination_hostgroup,active,match_digest,apply)
VALUES ('appuser',11,1,'^SELECT ',1);
LOAD MYSQL QUERY RULES TO RUNTIME;
SAVE MYSQL QUERY RULES TO DISK;
select hostgroup_id,hostname,port,status,weight from runtime_mysql_servers;
```

??? example "Expected output"

    ```{.text .no-copy}
    +--------------+---------------+------+---------+--------+
    | hostgroup_id | hostname      | port | status  | weight |
    +--------------+---------------+------+---------+--------+
    | 10           | 192.168.70.73 | 3306 | ONLINE  | 1000   |
    | 10           | 192.168.70.72 | 3306 | SHUNNED | 1000   |
    | 10           | 192.168.70.71 | 3306 | SHUNNED | 1000   |
    | 11           | 192.168.70.72 | 3306 | ONLINE  | 1000   |
    | 11           | 192.168.70.71 | 3306 | ONLINE  | 1000   |
    | 12           | 192.168.70.72 | 3306 | ONLINE  | 1000   |
    | 12           | 192.168.70.71 | 3306 | ONLINE  | 1000   |
    +--------------+---------------+------+---------+--------+
    7 rows in set (0.00 sec)
    ```

In hostgroup 10, only the writer node is `ONLINE`.
The other two nodes show `SHUNNED` in hostgroup 10 and `ONLINE` in hostgroups 11 and 12.

ProxySQL routes the statements of `appuser` as follows:

* `SELECT ... FOR UPDATE` statements go to the writer hostgroup `10`.

* Other `SELECT` statements go to the reader hostgroup `11`.

* All other statements go to the default hostgroup of `appuser`.

You set the default hostgroup when you create `appuser`.

This rule set is a basic example for a test environment.
In production, review the `stats_mysql_query_digest` table.
Then route only the selected queries to the readers.

!!! admonition "See also"

    [ProxySQL Documentation: `mysql_query_rules` table :octicons-link-external-16:](https://proxysql.com/documentation/main-runtime/#query-routing)

### ProxySQL failover behavior

Notice that all servers were inserted into the `mysql_servers` table with
`hostgroup_id` set to 10:

```sql
SELECT * FROM mysql_servers;
```

??? example "Expected output"

    ```{.text .no-copy}
    +--------------+---------------+------+--------+     +---------+
    | hostgroup_id | hostname      | port | weight | ... | comment |
    +--------------+---------------+------+--------+     +---------+
    | 10           | 192.168.70.71 | 3306 | 1000   |     |         |
    | 10           | 192.168.70.72 | 3306 | 1000   |     |         |
    | 10           | 192.168.70.73 | 3306 | 1000   |     |         |
    +--------------+---------------+------+--------+     +---------+
    3 rows in set (0.00 sec)
    ```

This configuration implies that ProxySQL elects the writer automatically.
If the writer goes offline, ProxySQL elects another node as the writer (failover).
ProxySQL ranks the nodes by weight, then by hostname, then by port.
The highest value ranks first.
With equal weights, the node with the highest hostname is the writer.
To prefer a node, assign a higher weight to this node.
ProxySQL directs all write requests to the writer.

In this configuration, `writer_is_also_reader` is `2`.
The writer does not serve read requests.
Only the backup writers serve read requests.

When a node returns online (failback), ProxySQL selects the writer again in the same order.
The returning node becomes the writer if this node ranks first.

!!! admonition "See also"

    [ProxySQL Documentation: Galera Configuration :octicons-link-external-16:](https://proxysql.com/documentation/galera-configuration/)

<!-- seealso: :ref:`proxysql.automatic-failover` -->

### Creating a ProxySQL monitoring user

To enable monitoring of Percona XtraDB Cluster nodes in ProxySQL, create a user with `USAGE`
privilege on any node in the cluster and configure the user in ProxySQL.

Replace `<PROXYSQL_IP>` and `<MONITOR_PASSWORD>` in the following commands.
Use the IP address of the ProxySQL node and a strong password.

The following example adds a monitoring user on Node 2 if you use the `caching_sha2_password` authentication method:

```sql
CREATE USER 'proxysql'@'<PROXYSQL_IP>'
        IDENTIFIED WITH caching_sha2_password
        BY '<MONITOR_PASSWORD>';
```

Run the following command for either authentication method.
The command gives the `proxysql` user account permission to connect to any database.
The user account can perform basic actions, such as a read-only check.
Tools that monitor or interact with a MySQL server often use this privilege.

```sql
GRANT USAGE ON *.* TO 'proxysql'@'<PROXYSQL_IP>';
```

The following example shows how to configure this user on the ProxySQL node:

```sql
UPDATE global_variables SET variable_value='proxysql'
WHERE variable_name='mysql-monitor_username';
UPDATE global_variables SET variable_value='<MONITOR_PASSWORD>'
WHERE variable_name='mysql-monitor_password';
```

### Saving and loading the configuration

To load this configuration at runtime, issue the `LOAD` command. To save these
changes to disk (ensuring that they persist after ProxySQL shuts down), issue
the `SAVE` command.

```sql
LOAD MYSQL VARIABLES TO RUNTIME;
SAVE MYSQL VARIABLES TO DISK;
```

To confirm that ProxySQL monitors the nodes, check the monitoring logs:

```sql
SELECT * FROM monitor.mysql_server_connect_log ORDER BY time_start_us DESC LIMIT 6;
```

??? example "Expected output"

    ```{.text .no-copy}
    +---------------+------+------------------+-------------------------+---------------+
    | hostname      | port | time_start_us    | connect_success_time_us | connect_error |
    +---------------+------+------------------+-------------------------+---------------+
    | 192.168.70.71 | 3306 | 1469635762434625 | 1695                    | NULL          |
    | 192.168.70.72 | 3306 | 1469635762434625 | 1779                    | NULL          |
    | 192.168.70.73 | 3306 | 1469635762434625 | 1627                    | NULL          |
    | 192.168.70.71 | 3306 | 1469635642434517 | 1557                    | NULL          |
    | 192.168.70.72 | 3306 | 1469635642434517 | 2737                    | NULL          |
    | 192.168.70.73 | 3306 | 1469635642434517 | 1447                    | NULL          |
    +---------------+------+------------------+-------------------------+---------------+
    6 rows in set (0.00 sec)
    ```

```sql
SELECT * FROM monitor.mysql_server_ping_log ORDER BY time_start_us DESC LIMIT 6;
```

??? example "Expected output"

    ```{.text .no-copy}
    +---------------+------+------------------+----------------------+------------+
    | hostname      | port | time_start_us    | ping_success_time_us | ping_error |
    +---------------+------+------------------+----------------------+------------+
    | 192.168.70.71 | 3306 | 1469635762416190 | 948                  | NULL       |
    | 192.168.70.72 | 3306 | 1469635762416190 | 803                  | NULL       |
    | 192.168.70.73 | 3306 | 1469635762416190 | 711                  | NULL       |
    | 192.168.70.71 | 3306 | 1469635702416062 | 783                  | NULL       |
    | 192.168.70.72 | 3306 | 1469635702416062 | 631                  | NULL       |
    | 192.168.70.73 | 3306 | 1469635702416062 | 542                  | NULL       |
    +---------------+------+------------------+----------------------+------------+
    6 rows in set (0.00 sec)
    ```

The previous examples show that ProxySQL is able to connect and ping the nodes
you added.

To enable monitoring of these nodes, load them at runtime:

```sql
LOAD MYSQL SERVERS TO RUNTIME;
```

### Creating ProxySQL Client User

ProxySQL must have users that can access backend nodes to manage connections.

Replace `<APPUSER_PASSWORD>` in the following commands with a strong password.
Use the same password in every step that uses the `appuser` account.
Replace `<PROXYSQL_IP>` with the IP address of the ProxySQL node.

To add a user, insert the credentials and the default hostgroup into the `mysql_users` table:

```sql
INSERT INTO mysql_users (username,password,default_hostgroup) VALUES ('appuser','<APPUSER_PASSWORD>',10);
```

The value `10` is the writer hostgroup. ProxySQL sends statements that no query rule matches to this hostgroup.

The following example shows the output:

??? example "Expected output"

    ```{.text .no-copy}
    Query OK, 1 row affected (0.00 sec)
    ```

!!! note

    ProxySQL accepts user passwords in plain text or in hashed form.

    !!! admonition "See also"

        [More information about password management in ProxySQL :octicons-link-external-16:](https://proxysql.com/documentation/password-management/)

Load the user into runtime space.
Save these changes to disk so that they persist after ProxySQL stops:

```sql
LOAD MYSQL USERS TO RUNTIME;
SAVE MYSQL USERS TO DISK;
```

To test the user account, connect as that user:

```shell
mysql -u appuser -p<APPUSER_PASSWORD> -h 127.0.0.1 -P 6033
```

??? example "Expected output"

    ```{.text .no-copy}
    Welcome to the MySQL monitor.  Commands end with ; or \g.
    Your MySQL connection id is 1491
    Server version: ... (ProxySQL)
    ...
    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
    ```

The following example adds an `appuser` user account if you use the `caching_sha2_password` authentication method:

```sql
CREATE USER 'appuser'@'<PROXYSQL_IP>'
        IDENTIFIED WITH caching_sha2_password
        BY '<APPUSER_PASSWORD>';
```

The following example command grants the `appuser` account all privileges on the `sysbenchdb` database.
If you use a different database name for `sysbench`, change the name here.

```sql
GRANT ALL ON sysbenchdb.* TO 'appuser'@'<PROXYSQL_IP>';
```

## Verification checklist

Run the following checks after setup to confirm that the virtual sandbox works.

1. Verify ProxySQL admin login:

    ```shell
    mysql -u admin -padmin -h 127.0.0.1 -P 6032
    ```

    Expected result: ProxySQL admin prompt opens without errors.

2. Verify backend status in ProxySQL:

    ```sql
    SELECT hostgroup_id,hostname,port,status FROM runtime_mysql_servers;
    ```

    Expected result: each backend node shows `ONLINE` in at least one hostgroup.

3. Verify that ProxySQL routes a query to a backend node:

    ```shell
    mysql -u appuser -p<APPUSER_PASSWORD> -h 127.0.0.1 -P 6033 -e "SELECT @@hostname;"
    ```

    Expected result: query returns a backend node hostname.

4. Verify failover behavior (sanity check):

    * Stop the node that is `ONLINE` in hostgroup 10.

    * Re-run:

        ```sql
        SELECT hostgroup_id,hostname,port,status FROM runtime_mysql_servers;
        ```

    Expected result: the stopped node appears in hostgroup 13.
    Hostgroup 13 is the offline hostgroup.
    Another node becomes the `ONLINE` writer in hostgroup 10.
    The remaining nodes continue serving traffic.

## Testing the cluster with the sysbench benchmark tool

After you set up Percona XtraDB Cluster in your testing environment, you can test it using
the `sysbench` benchmarking tool.

1.  Create a database (sysbenchdb in this example; you can use a
    different name):

    ```sql
    CREATE DATABASE sysbenchdb;
    ```

    The following output confirms that MySQL created the database:

    ??? example "Expected output"

        ```{.text .no-copy}
        Query OK, 1 row affected (0.01 sec)
        ```

2.  Populate the table with data for the benchmark.
    Set `--mysql-db` to the database that you created.
    Set `--mysql-user` to the user with full access to this database:

    ```shell
    sysbench /usr/share/sysbench/oltp_insert.lua --mysql-db=sysbenchdb \
    --mysql-host=127.0.0.1 --mysql-port=6033 --mysql-user=appuser \
    --mysql-password=<APPUSER_PASSWORD> --db-driver=mysql --threads=10 --tables=10 \
    --table-size=1000 prepare
    ```

3.  Run the benchmark on port 6033:

    ```shell
    sysbench /usr/share/sysbench/oltp_read_write.lua --mysql-db=sysbenchdb \
    --mysql-host=127.0.0.1 --mysql-port=6033 --mysql-user=appuser \
    --mysql-password=<APPUSER_PASSWORD> --db-driver=mysql --threads=10 --tables=10 \
    --table-size=1000 --time=100 --report-interval=10 run
    ```

---

For more information, see:

* [Load balancing with ProxySQL](load-balance-proxysql.md#load-balance-with-proxysql)
* [Configure on RHEL](configure-cluster-rhel.md#configure-a-cluster-on-red-hat-based-distributions)
* [Verify replication in Percona XtraDB Cluster](verify-replication.md)
* [Crash recovery](crash-recovery.md)
* [High availability](high-availability.md)

