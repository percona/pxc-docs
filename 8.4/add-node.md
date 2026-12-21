> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-xtradb-cluster/8.4/llms.txt).

# Add nodes to cluster

Percona XtraDB Cluster uses the [`wsrep_cluster_address`](https://docs.percona.com/percona-xtradb-cluster/8.4/wsrep-system-index.md#wsrep_cluster_address) variable to determine how a node starts. An empty value initializes the first node and starts the cluster. See [Bootstrap the first node](https://docs.percona.com/percona-xtradb-cluster/8.4/bootstrap.md). A value with the address of at least one running node adds the new node to an existing cluster. Percona XtraDB Cluster provisions properly configured new nodes automatically.

Note

Before you add a node to the cluster, review the following:

- When a node joins the cluster, State Snapshot Transfer replaces its existing data and configuration with data from the DONOR node.
- When multiple nodes join at the same time, network traffic increases. Add nodes one at a time.
- SSL certificates must exist on the first node and on every node you plan to add. Use identical key and certificate files on all nodes. See [Generate SSL certificates for the cluster](https://docs.percona.com/percona-xtradb-cluster/8.4/generate-certificates.md#generate-ssl-certificates-for-the-cluster).

Percona XtraDB Cluster uses [Percona XtraBackup](https://www.percona.com/software/mysql-database/percona-xtrabackup) for [State Snapshot Transfer](https://docs.percona.com/percona-xtradb-cluster/8.4/glossary.md#sst) by default. Starting with 8.4.4-4, [Clone SST](https://docs.percona.com/percona-xtradb-cluster/8.4/clone-sst.md) is also available. The [`wsrep_sst_method`](https://docs.percona.com/percona-xtradb-cluster/8.4/wsrep-system-index.md#wsrep_sst_method) variable defaults to `xtrabackup-v2`. To use Clone SST, set it to `clone` on the joining node. See [Enable the Clone SST Method](https://docs.percona.com/percona-xtradb-cluster/8.4/clone-sst.md#enable-the-clone-sst-method).

## Start the first node

To start the first node, see [Bootstrap the first node](https://docs.percona.com/percona-xtradb-cluster/8.4/bootstrap.md). The first node initializes the cluster. Nodes added after the first node join an existing cluster.

## Start the second node

Start the second node, `[root@pxc2 ~]#`, using the following command:

```shell
systemctl start mysql
```

The node starts and receives SST automatically.

To check the status of the second node, `mysql@pxc2>`, run the following:

```sql
SHOW STATUS LIKE 'wsrep%';
```

Expected output

```text
+----------------------------------+--------------------------------------------------+
| Variable_name                    | Value                                            |
+----------------------------------+--------------------------------------------------+
| wsrep_local_state_uuid           | a08247c1-5807-11ea-b285-e3a50c8efb41             |
| ...                              | ...                                              |
| wsrep_local_state                | 4                                                |
| wsrep_local_state_comment        | Synced                                           |
| ...                              |                                                  |
| wsrep_cluster_size               | 2                                                |
| wsrep_cluster_status             | Primary                                          |
| wsrep_connected                  | ON                                               |
| ...                              | ...                                              |
| wsrep_provider_capabilities      | :MULTI_MASTER:CERTIFICATION: ...                 |
| wsrep_provider_name              | Galera                                           |
| wsrep_provider_vendor            | Codership Oy <info@codership.com>                |
| wsrep_provider_version           | 4.3(r752664d)                                    |
| wsrep_ready                      | ON                                               |
| ...                              | ...                                              |
+----------------------------------+--------------------------------------------------+
75 rows in set (0.00 sec)
```

The `SHOW STATUS` output confirms that the second node joined the cluster:

- Cluster size: two nodes
- Cluster status: primary component
- Connection status: fully connected and ready for write-set replication

If the second node’s state is `Synced`, the node received full [SST](https://docs.percona.com/percona-xtradb-cluster/8.4/glossary.md#sst) and synchronized with the cluster. This state matches the previous example. You can add the next node.

Note

If the node’s state is `Joiner`, SST has not finished. Do not add new nodes until all other nodes reach `Synced` state.

## Start the third node

To add the third node, `[root@pxc3 ~]#`, start the node:

```shell
systemctl start mysql
```

To check the status of the third node, `mysql@pxc3>`, run the following:

```sql
SHOW STATUS LIKE 'wsrep%';
```

The `SHOW STATUS` output confirms that the third node joined the cluster:

- Cluster size: three nodes
- Cluster status: primary component
- Connection status: fully connected and ready for write-set replication

Expected output

```text
+----------------------------+--------------------------------------+
| Variable_name              | Value                                |
+----------------------------+--------------------------------------+
| wsrep_local_state_uuid     | c2883338-834d-11e2-0800-03c9c68e41ec |
| ...                        | ...                                  |
| wsrep_local_state          | 4                                    |
| wsrep_local_state_comment  | Synced                               |
| ...                        | ...                                  |
| wsrep_cluster_size         | 3                                    |
| wsrep_cluster_status       | Primary                              |
| wsrep_connected            | ON                                   |
| ...                        | ...                                  |
| wsrep_ready                | ON                                   |
+----------------------------+--------------------------------------+
40 rows in set (0.01 sec)
```

## Next steps

After you add all nodes to the cluster, [verify replication](https://docs.percona.com/percona-xtradb-cluster/8.4/verify-replication.md#verify-replication). Run queries and change data on different nodes. Confirm that the cluster synchronizes the changes across all nodes.
