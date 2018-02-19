## Powerdns

`apt-get install pdns-server pdns-backend-sqlite3`

PDNS sample [files](https://github.com/dsnezhkov/foxtrot/tree/master/deployment/pdns)

### With SQL backend

SQL plugin `/etc/powerdns/pdns.d/pdns.local.gsqlite3.conf`
Global `/etc/powerdns/pdns.conf`

file: `powerdns.conf`
```conf
allow-dnsupdate-from=0.0.0.0/0
api=yes
api-key=************
dnsupdate=yes
include-dir=/etc/powerdns/pdns.d
launch=
security-poll-suffix=
setgid=pdns
setuid=pdns
### Optional
#webserver=yes
#webserver-address=0.0.0.0
#webserver-port=8081
```

`pdns_server --launch=gpgsql --config`

### View records
`sqlite3 /var/lib/powerdns/pdns.sqlite3`

### Generate TSIG keys
`pdnsutil generate-tsig-key test2 hmac-sha256`
`pdnsutil  list-tsig-keys`

