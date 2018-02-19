
# Foxtrot C2 


 C&C Infrastructure to deliver files and shuttle command execution instructions 
 between an external actor and an internal agent, over Firefox Send service,  
 with a command channel over DNS.



### TODO: 
 - WebAPI for DNS updates
 - slave -> master safe content listing and fetch
 - tracking system of slaves at the master's side
 
 
Install packages:

`apt-get install pdns-server pdns-backend-sqlite3`


`pdns_server --launch=gpgsql --config`

`sqlite3 /var/lib/powerdns/pdns.sqlite3`

`rsync -avz root@138.68.234.147:/root/pdns pdns`
`pdnsutil  list-tsig-keys`
`pdnsutil generate-tsig-key test2 hmac-sha256`

## Powerdns
### Powerdns settings

Global `/etc/powerdns/pdns.conf`
SQL plugin `/etc/powerdns/pdns.d/pdns.local.gsqlite3.conf`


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
## Nginx reverse proxy  
PDNS backchannel development - Work in progress
see file: `powerdns.nginx` 
query over HTTP:
`curl -v -k -X GET  -H 'X-API-Key: ********' https://138.68.234.147/api/v1/servers/localhost/zones/s3bucket.stream.`

`./pdns.py  add_zones --apikey "" --apihost 172.31.26.65  --apiport 8080 --zone "brtknd.pw" --zoneType NATIVE --content "ns1.brtknd.pw hostmaster.brtknd.pw 2017101501 10800 3600 604800 3600" --apiversion /api/v1 --disabled False`

`curl -v -X POST  -H 'X-API-Key: xxx' --data "@/home/admin/pdnsc/record.json" http://172.31.26.65:8080/api/v1/servers/localhost/zones`

`dig @138.68.234.147 +noall +answer s3bucket.stream any`


###  https://doc.powerdns.com/md/authoritative/dnsupdate/
select id from domains where name='s3bucket.stream';
1

insert into domainmetadata(domain_id, kind, content) values(1, 'ALLOW-DNSUPDATE-FROM','0.0.0.0/0');
insert into tsigkeys (name, algorithm, secret) values ('test', 'hmac-md5', 'kp4/24gyYsEzbuTVJRUMoqGFmN3LYgVDzJ/3oRSP7ys=');
insert into domainmetadata (domain_id, kind, content) values (1, 'TSIG-ALLOW-DNSUPDATE', 'test');

or:

`generate-tsig-key test hmac-md5`
