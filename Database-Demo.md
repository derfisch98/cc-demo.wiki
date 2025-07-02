# Database encryption demonstration

## Prerequesites

- A SEV-enabled VM based on the introductory setup
- A mariaDB instance running on the VM

## DB setup

> Install and setup mariadb on the VM

```bash
# dnf install mariadb-server
# systemctl enable mariadb --now
# mysql_secure_installation
```

> Answer the questions as desired. This guide will use the default root user without any further authentication. Note that this is not safe for production purposes.
> create the schema used in the following steps

```bash
# mysql -u root -p
mysql> create schema demo;
mysql> \q
```

## Encrypting the database

> MariaDB offers a feature called TDE - Transparent Data Encryption - in this section we will set up TDE in order to encrypt table data *At Rest*
> Since SEV in our current setup only encrypts the memory of the VM, it is still possible to steal data by reading the VMs hard drive. TDE aims to encrypt this dimension.

### Generating a Key

> TDE requires a Key which is used to encrypt and decrypt the table data. MariaDB offers a selection of Plugins for this, however the easiest way is to create a Keyfile using Openssl.
> We will use this approach for our setup.

```bash
# mkdir -p /etc/mysql/encryption
# echo "1;"$(openssl rand -hex 32) > /etc/mysql/encryption/keyfile
# openssl rand -hex 128 > /etc/mysql/encryption/keyfile.key
# openssl enc -aes-256-cbc -md sha1 -pass file:/etc/mysql/encryption/keyfile.key -in /etc/mysql/encryption/keyfile -out /etc/mysql/encryption/keyfile.enc
```

> this will create a keyfile which is also encrypted itself using AES. Now delete the plain format keyfile and restrict the file permissions for our key.

```bash
# rm -f /etc/mysql/encryption/keyfile
# chown -R mysql:mysql /etc/mysql
# chmod -R 500 /etc/mysql
```

### Enabling TDE

> edit <code>/etc/my.cnf.d/mariadb-server.cnf</code>. under the [mariadb] section, add the following:

```conf
plugin_load_add = file_key_management
file_key_management_filename = /etc/mysql/encryption/keyfile.enc
file_key_management_filekey = FILE:/etc/mysql/encryption/keyfile.key
file_key_management_encryption_algorithm = AES_CTR

innodb_encrypt_tables = FORCE
innodb_encrypt_log = ON
innodb_encrypt_temporary_tables = ON

encrypt_tmp_disk_tables = ON
encrypt_tmp_files = ON
encrypt_binlog = ON
aria_encrypt_tables = ON

innodb_encryption_threads = 4
innodb_encryption_rotation_iops = 2000
```

> save and quit. restart mariadb and create some test data. Data written to disk should now appear in encrypted form.

```bash
# systemctl restart mariadb
# mysql -u root -p -D demo
```

```sql
create table users (
  id int auto_increment primary key,
  username varchar(128) not null,
  password varchar(128) not null
);
```

> now fill the table with some dummy data. Then use flush to force a write to disk.

```sql
flush tables demo.users for export;
```

> now take a look into the ibd file where the table data is usually stored in plain text. it should appear in encrypted form.

```bash
# strings /var/lib/mysql/demo/users.ibd
```

## SEV demonstration using an In-Memory table

> create an in-memory table on the database. Data written to this table will not persist between reboots, but serves nicely to demonstrate that SEV does encrypt the VMs memory.

```sql
set max_heap_table_size = 1024*516;
create table demomem (val varchar(16)) engine = memory;
set max_heap_table_size = @@max_heap_table_size;
```

> now write some value to the table. then, perform a memory dump as shown in the introductory manual.
> you will see that the value is nowhere to be found. for a contrast, clone the VM and disable SEV. write another value to the table on the unencrypted VM, then perform another dump and search for that value. it will show up.