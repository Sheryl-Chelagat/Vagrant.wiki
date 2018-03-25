Auf folgende Weise wurde der DNS-Server und Client erstellt:

## DNS-Server und Client erstellen
1. Vagrantfile erstellt
2. Die Dokumente named.conf.local, db.56.168.192, db.test.local, bind9 und resolv.conf erstellen und die endung .txt löschen. 
3. Mit **vagrant up** Vagrantfile starten.

## Testing
1. Per vagrant ssh Server auf Server verbinden 
2. Mit **dig @127.0.0.1**, kommt Antwort: 

`; <<>> DiG 9.10.3-P4-Ubuntu <<>> @127.0.0.1`

`; (1 server found)`

`;; global options: +cmd`

`;; Got answer:`

`;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15970`

`;; flags: qr rd ra ad; QUERY: 1, ANSWER: 13, AUTHORITY: 0, ADDITIONAL: 1`

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;.                              IN      NS

;; ANSWER SECTION:
.                       365575  IN      NS      j.root-servers.net.
.                       365575  IN      NS      b.root-servers.net.
.                       365575  IN      NS      k.root-servers.net.
.                       365575  IN      NS      m.root-servers.net.
.                       365575  IN      NS      g.root-servers.net.
.                       365575  IN      NS      c.root-servers.net.
.                       365575  IN      NS      l.root-servers.net.
.                       365575  IN      NS      h.root-servers.net.
.                       365575  IN      NS      a.root-servers.net.
.                       365575  IN      NS      d.root-servers.net.
.                       365575  IN      NS      f.root-servers.net.
.                       365575  IN      NS      e.root-servers.net.
.                       365575  IN      NS      i.root-servers.net.

;; Query time: 0 msec
;; SERVER: 127.0.0.1#53(127.0.0.1)
;; WHEN: Sun Mar 25 08:56:47 UTC 2018
;; MSG SIZE  rcvd: 239

3. Mit **dig @192.168.56.100** oder mit **dig @DNSServer**, kommt Antwort:
; <<>> DiG 9.10.3-P4-Ubuntu <<>> @192.168.56.100
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 32713
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 13, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;.                              IN      NS

;; ANSWER SECTION:
.                       365289  IN      NS      b.root-servers.net.
.                       365289  IN      NS      i.root-servers.net.
.                       365289  IN      NS      f.root-servers.net.
.                       365289  IN      NS      j.root-servers.net.
.                       365289  IN      NS      c.root-servers.net.
.                       365289  IN      NS      g.root-servers.net.
.                       365289  IN      NS      a.root-servers.net.
.                       365289  IN      NS      l.root-servers.net.
.                       365289  IN      NS      d.root-servers.net.
.                       365289  IN      NS      h.root-servers.net.
.                       365289  IN      NS      e.root-servers.net.
.                       365289  IN      NS      m.root-servers.net.
.                       365289  IN      NS      k.root-servers.net.

;; Query time: 0 msec
;; SERVER: 192.168.56.100#53(192.168.56.100)
;; WHEN: Sun Mar 25 09:01:33 UTC 2018
;; MSG SIZE  rcvd: 239

4. Mit **dig DNSServer.test.local**, kommt Antwort (da keine Domain vorhanden ist):
 dig DNSServer.test.local

; <<>> DiG 9.10.3-P4-Ubuntu <<>> DNSServer.test.local
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 58678
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;DNSServer.test.local.          IN      A

;; Query time: 7 msec
;; SERVER: 10.0.2.3#53(10.0.2.3)
;; WHEN: Sun Mar 25 09:05:59 UTC 2018
;; MSG SIZE  rcvd: 38

5. mit **vagrant ssh Client** auf Client verbinden und in **etc/resolv.conf** steht: nameserver 192.168.56.100


