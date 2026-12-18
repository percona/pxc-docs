# Enable SELinux

SELinux helps protects the user’s home directory data. SELinux provides the following:

* Prevents unauthorized users from exploiting the system

* Allows authorized users to access files

* Used as a role-based access control system

For more information, see [Percona Server and SELinux :octicons-link-external-16:](https://docs.percona.com/percona-server/{{vers}}/selinux.html)

Red Hat Enterprise Linux (RHEL) distributes a policy module to extend the SELinux policy module for `mysqld`. We provide the following:

* Extended module for pxc - an extension of the default module for mysqld distributed by the operating system.

* wsrep-sst-xtrabackup-v2 - allows execution of the xtrabackup-v2 SST script

## Modify policies

Modifications described in [Percona Server and SELinux :octicons-link-external-16:](https://docs.percona.com/percona-server/{{vers}}/selinux.html) can also be applied for *Percona XtraDB Cluster*.

To adjust PXC-specific configurations, especially SST/IST ports, use the following procedures as `root`:

To enable port `14567` instead of the default port `4567`:

Find the tag associated with the `4567` port:

```shell
semanage port -l | grep 4567
tram_port_t tcp 4567
```

Run a command to find which rules grant mysqld access to the port:

```shell
sesearch -A -s mysqld_t -t tram_port_t -c tcp_socket
Found 5 semantic av rules:
    allow mysqld_t port_type : tcp_socket { recv_msg send_msg } ;
    allow mysqld_t tram_port_t : tcp_socket { name_bind name_connect } ;
    allow mysqld_t port_type : tcp_socket { recv_msg send_msg } ;
    allow mysqld_t port_type : tcp_socket name_connect ;
    allow nsswitch_domain port_type : tcp_socket { recv_msg send_msg } ;
```

You could tag port 14567 with the `tramp_port_t` tag, but this tag may cause issues because port 14567 is not a TRAM port. Use the general `mysqld_port_t` tag to add ports. For example, the following command adds port 14567 to the policy module with the `mysqld_port_t` tag.

```shell
semanage port -a -t mysqld_port_t -p tcp 14567
```

You can verify the addition with the following command:

```shell
semanage port -l | grep 14567
mysqld_port_t                  tcp      4568, 14567, 1186, 3306, 63132-63164
```

To see the tag associated with the 4444 port, run the following command:

```shell
semanage port -l | grep 4444
kerberos_port_t                tcp      88, 750, 4444
kerberos_port_t                udp      88, 750, 4444
```

To find the rules associated with `kerberos_port_t`, run the following:

```shell
sesearch -A -s mysqld_t -t kerberos_port_t -c tcp_socket
Found 9 semantic av rules:
allow mysqld_t port_type : tcp_socket { recv_msg send_msg } ;
allow mysqld_t rpc_port_type : tcp_socket name_bind ;
allow mysqld_t port_type : tcp_socket { recv_msg send_msg } ;
allow mysqld_t port_type : tcp_socket name_connect ;
allow nsswitch_domain kerberos_port_t : tcp_socket name_connect ;
allow nsswitch_domain kerberos_port_t : tcp_socket { recv_msg send_msg } ;
allow nsswitch_domain reserved_port_type : tcp_socket name_connect ;
allow mysqld_t reserved_port_type : tcp_socket name_connect ;
allow nsswitch_domain port_type : tcp_socket { recv_msg send_msg } ;
```

If you require port 14444 added, use the same method used to add port 14567.

If you must use a port that is already tagged, you can use either of the following ways:

* Change the port tag to `mysqld_port_t`

* Adjust the mysqld/sst script policy module to allow access to the given port. This method is better since all PXC-related adjustments are within the PXC-related policy modules.

## Work with `pxc_encrypt_cluster_traffic`

By default, the `pxc_encrypt_cluster_traffic` is `ON`, which means that all cluster traffic is protected with certificates. However, these certificates cannot be located in the data directory since that location is overwritten during the SST process.

Review [How to set up the certificates](encrypt-traffic.md#encrypt-replication-traffic). When SELinux is enabled, mysqld must have access to these certificates. The following items must be checked or considered:

* Certificates inside `/etc/mysql/certs/` directory must use the `mysqld_etc_t` tag. This tag is applied automatically when the files are copied into the directory. When they are moved, the files retain their original context.

* Certificates are accessible to the mysql user. The server certificates should be readable only by this user.

* Certificates without the proper SELinux context can be restored with the following command:

  ```shell
  restorecon -v /etc/mysql/certs/*
  ```

## Troubleshoot SELinux denials

SELinux logs a denial when `mysqld` tries an action that the policy does not allow. Custom ports and custom directories cause most denials.

The `mysqld_t` domain runs in permissive mode by default. In this mode, SELinux logs denials and does not block `mysqld`. Review the denials before you remove permissive mode.

Find the denials in the audit log:

```shell
sudo ausearch -m avc -ts today
```

Look for `mysqld_t` in the `scontext` field of each denial.

### Label a custom data directory

Label a data directory outside the default location with the `mysqld_db_t` type. The following example labels `/mnt/data`:

```shell
sudo semanage fcontext -a -t mysqld_db_t "/mnt/data(/.*)?"
sudo restorecon -Rv /mnt/data
```

### Label a custom certificate directory

Label a certificate directory outside `/etc/mysql/certs` with the `mysqld_etc_t` type:

```shell
sudo semanage fcontext -a -t mysqld_etc_t "<CERTIFICATE_DIRECTORY>(/.*)?"
sudo restorecon -Rv <CERTIFICATE_DIRECTORY>
```

### Check port labels

Check the label of a denied port before you change the policy. Use the commands in [Modify policies](#modify-policies).

If the port already has a label, `semanage port -a` modifies the label and prints "Port already defined, modifying instead". To change an existing label explicitly, use `-m` instead of `-a`.

### Create a local policy module

If denials remain after you label the directories and ports, generate a policy module from the logged denials:

```shell
sudo ausearch -m avc -ts today | audit2allow -M pxc_local
```

Review the `pxc_local.te` file before you install the module. The module must grant only the access that PXC needs.

Install the module:

```shell
sudo semodule -i pxc_local.pp
```

Repeat the action that triggers the denial. Check the audit log again.

## Enable enforcing mode for PXC

The process, mysqld, runs in permissive mode, by default, even if SELinux runs in enforcing mode:

```shell
semodule -l | grep permissive
permissive_mysqld_t
permissivedomains
```

After ensuring that the system journal does not list any issues, the administrator can remove the permissive mode for mysqld_t:

```shell
semanage permissive -d mysqld_t
```