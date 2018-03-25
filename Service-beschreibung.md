## Beschreibung
"DNS-Server mit allen Konfigurationen mit einem Shared Folder um Dateien vom Gerät in die VM zu übertragen, für die Konfiguration und einem Client"

## Services auf Server 1
DNS-Server

## Services auf Server 2
Client (DNS abfragen) 

## Zugriff
Per vagrant ssh Client oder Server

## Test
1. Auf dem Server(DNSServer): dig @127.0.0.1 oder @129.168.56, etc. (beispiele auf Github, in meiner Doku :https://github.com/Sheryl-Chelagat/Vagrant/wiki/Dokumentation:-DNS-Server-mit-Vagrant-erstellen) ausführen (es sollte der Autpoot  von: https://wiki.ubuntuusers.de/Archiv/DNS-Server_Bind/, unter dem Punkt: Starten des DNS und testen der Funktion oder von meiner Doku, auf Github kommen).
2. auf dem Client: auf: /etc/ mit nano resolv.conf in der Datei den DNS-Server konfigurieren. Die eingetragenen DNS-Server stehen unter “nameserver”.