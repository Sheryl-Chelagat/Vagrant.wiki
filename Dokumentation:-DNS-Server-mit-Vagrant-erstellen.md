Auf folgende Weise wurde der DNS-Server und Client erstellt:

# DNS-Server und Client erstellen
1. Vagrantfile erstellt (siehe das Dokument Vagrantfile)
2. Die Dokumente named.conf.local, db.56.168.192, db.test.local, bind9 und resolv.conf erstellen und die Endung .txt löschen. 
3. Mit **vagrant up** Vagrantfile starten.

# Testing
## Testing am 23.03.2018
### Server
1. Per vagrant ssh Server auf Server verbinden 
2. Mit **dig @127.0.0.1**, kommt Antwort: 

`; <<>> DiG 9.10.3-P4-Ubuntu <<>> @127.0.0.1`

`; (1 server found)`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15970`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 13, AUTHORITY: 0, ADDITIONAL: 1`

3. Mit **dig @192.168.56.100** oder mit **dig @DNSServer**, kommt Antwort:

`; <<>> DiG 9.10.3-P4-Ubuntu <<>> @192.168.56.100`

`; (1 server found)`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 32713`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 13, AUTHORITY: 0, ADDITIONAL: 1`


4. Mit **dig DNSServer.test.local**, kommt Antwort (da keine Domain vorhanden ist):
 
`; <<>> DiG 9.10.3-P4-Ubuntu <<>> DNSServer.test.local`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 58678`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 0`

### Client
1. mit **vagrant ssh Client** auf Client verbinden und in **etc/resolv.conf** steht: nameserver 192.168.56.100

## Testing am 24.03.2018
### Server
1. **dig @192.168.56.100**: `dig: parse of /etc/resolv.conf failed`
2. Im **resolv.conf**: 

`nameserver 192.168.56.100`

`search tbz.local`

3. Im Vagrantfile die Zeilen 21 und 27 ausklammern  

### Client






