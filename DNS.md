## bind9

tap runs a DNS server, `bind9`, to serve DNS requests. 

Notably, it serves `*.csua.berkeley.edu`. `soda.berkeley.edu` is a `CNAME` entry that points to `soda.csua.berkeley.edu`

It has configuration stored in `/etc/bind9`. The configuration files are also located in https://github.com/CSUA/services-bind9 (root staff only for now).

## DNS utils

* Use `dig` to debug DNS.