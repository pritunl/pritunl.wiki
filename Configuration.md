## /etc/pritunl.conf

##### host_id

Host ID must be unique to all hosts in Pritunl cluster

##### debug

Set `true` to enable debugging

##### ssl

Set to `false` to disable ssl

##### static_cache

Set to `false` to disable caching of static www files

##### pooler

Set to `false` to disable user, org and dh param pool

##### temp_path

Directory for Pritunl temporary files

##### log_path

Path for init log output, after server is initialized log output will go to database

##### www_path

Directory for static www files

##### var_run_path

Run directory

##### uuid_path

Path for host_id file, the host_id option will override id in this file

##### bind_addr

Web server bind address

##### mongodb_uri

MongoDB cluster uri

##### mongodb_collection_prefix

Prefix for collection names

##### mongodb_read_preference

MongoDB read preference can be `primary`, `primaryPreferred`, `secondary`, `secondaryPreferred` or `nearest`

##### local_address_interface

Name of interface to get local address from