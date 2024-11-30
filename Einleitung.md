# Einführung


# Technische Voraussetzungen

## Hardware welche als Matter Hub (Matter Controller) verwendet werden kann:
* Google Nest-Produkte (z.B. Nest Hub (2. Generation) oder Nest Mini)
* Apple HomePod-Lautsprecher
* Amazon Echo-Geräte (z.B. Echo/Echo Dot Gen. 3,4,5 oder Echo Show)
* Samsung SmartThings Station 
Wenn threadfähige Endgeräte eingebunden werden sollen, ist eine Hardware notwendig, welche einen Thread Boarder Router integriert hat.

## Netzwerk
* Euer Netzwerk sollte IPv6 aktiviert haben und keine VLANs oder Systeme haben die UDP Routing unterbinden! Das gilt vom Hub zu ioBroker Host zu Handy-Apps - also alle miteinander müssen im gleichen Netzsegment sein
* Wer Docker nutzt muss aktuell "Host" mode nutzen - ebenfalls wegen UDP.
* Proxmox LXC gehen ebenso nicht weil die Proxmox Hosts keine IPv6 Adresse beziehen im Normalfall und damit IPv6 fehlt! Also Proxmox aktuell nur in einer VM die IPv6 hat




