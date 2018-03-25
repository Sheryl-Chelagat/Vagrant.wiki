Auf folgende Weise wurde der DNS-Server und Client (mit Hilfe von der Website https://wiki.ubuntuusers.de/Archiv/DNS-Server_Bind/) erstellt:

# DNS-Server und Client erstellen
1. Vagrantfile erstellt (siehe das Dokument Vagrantfile): Dort habe ich sehr viel herumprobieren müssen, da man z.B. am ende einen service bin9 start aber am Anfang keinen stop machen muss, etc.

2. Die Dokumente named.conf.local, db.56.168.192, db.test.local, bind9 und resolv.conf erstellen und die Endung .txt löschen. Das muss man machen, da sonst die Dateien als eine Text- und nicht als eine Konfigdatei gespeichert wird.

3. Mit **vagrant up** Vagrantfile starten.

# Testing
## Testing am 23.03.2018
### Server
1. Per **vagrant ssh Server** auf Server verbinden 
2. Mit service --status-all kommt:  `[ - ]  bind9`. Dies bedeutet aber nichts richtiges, da die Anzeige nicht heisst, dass der Service wirklich nicht läuft.
3. Mit **dig @127.0.0.1**, kommt Antwort: 

`; <<>> DiG 9.10.3-P4-Ubuntu <<>> @127.0.0.1`

`; (1 server found)`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15970`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 13, AUTHORITY: 0, ADDITIONAL: 1`

4. Mit **dig @192.168.56.100** oder mit **dig @DNSServer**, kommt Antwort:

`; <<>> DiG 9.10.3-P4-Ubuntu <<>> @192.168.56.100`

`; (1 server found)`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 32713`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 13, AUTHORITY: 0, ADDITIONAL: 1`


5. Mit **dig DNSServer.test.local**, kommt Antwort (da keine Domain vorhanden ist):
 
`; <<>> DiG 9.10.3-P4-Ubuntu <<>> DNSServer.test.local`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 58678`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 0`

### Client
1. mit **vagrant ssh Client** auf Client verbinden und in **etc/resolv.conf** steht: nameserver 192.168.56.100







