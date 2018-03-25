## Beschreibung
"DNS-Server mit allen Konfigurationen mit einem Shared Folder um Dateien vom Gerät in die VM zu übertragen, für die Konfiguration und einem Client"

## Services auf Server 1
DNS-Server

## Services auf Server 2
Client (DNS abfragen) 

## Zugriff
Per vagrant ssh Client oder Server

## Test
1. Auf dem Server(DNSServer): dig @127.0.0.1 oder @129.168.56, etc. (beispiele auf Github, in meiner Doku :https://github.com/Sheryl-Chelagat/Vagrant/wiki/Dokumentation:-DNS-Server-mit-Vagrant-erstellen) ausführen. Es sollte der Autpoot  von meiner Doku, auf Github kommen. **Achtung es wird mehr Inhalt haben als in meiner Doku, da ich nur das Nötigste hinein getan habe.**
2. auf dem Client: auf: /etc/ mit nano resolv.conf in der Datei den DNS-Server konfigurieren. Die eingetragenen DNS-Server stehen unter “nameserver”