# Anwendungsfälle des ioBroker Matter Adapters
Mit dem ioBroker Matter Adapter ist es möglich folgende Anwendungsfälle abzubilden:
* Matter-basierte Geräte können direkt mit ioBroker verknüpft und somit eingelesen / gesteuert werden
* Bereitstellung von ioBroker Geräten als Matter Bridges: Matter Bridges können mehrere Geräte enthalten und sind die einfachste Möglichkeit, ioBroker-Geräte in ein Matter-kompatibles Ökosystem zu integrieren.
* ioBroker stellt auf Basis von ioBroker-Geräten / ioBroker-States einzelne virtuelle Matter Geräte zur Verfügung, welche an einem Matter-kompatiblen Ökosystem angelernt werden können (Für Amazon Alexa sind nur Bridges möglich im Moment)

# Technische Voraussetzungen

## Hardware welche als Matter Hub (Matter Controller) verwendet werden kann:
* Google Nest-Produkte (z.B. Nest Hub (2. Generation) oder Nest Mini)
* Apple HomePod-Lautsprecher
* Amazon Echo-Geräte (z.B. Echo/Echo Dot Gen. 3,4,5 oder Echo Show)
* Samsung SmartThings Station 
Wenn threadfähige Endgeräte eingebunden werden sollen, ist eine Hardware notwendig, welche einen Thread Boarder Router integriert hat.
<br><br>
Ob eure Hardware geeignet ist, könnt ihr z.B. hier nachschauen: https://matter-smarthome.de/diese-geraete-produkte-sind-kompatibel-mit-matter/

## Netzwerk
* Euer Netzwerk sollte IPv6 aktiviert haben und keine VLANs oder Systeme haben die UDP Routing unterbinden! Das gilt vom Hub zu ioBroker Host zu Handy-Apps - also alle miteinander müssen im gleichen Netzsegment sein
* Wer Docker nutzt muss aktuell "Host" mode nutzen - ebenfalls wegen UDP.
* Proxmox LXC gehen ebenso nicht weil die Proxmox Hosts keine IPv6 Adresse beziehen im Normalfall und damit IPv6 fehlt! Also Proxmox aktuell nur in einer VM die IPv6 hat

## ioBroker
* Der ioBroker Matter Adapter braucht ~160 MByte RAM
* Ohne eine gültige ioBroker Assistenten-Lizenz (https://iobroker.pro/www/pricing#assistant) gelten folgende Limitierungen:
  * Anlegen von nur einer Bridge mit bis zu 5 Geräten in dieser Bridge
  * Anlegen von maximal 2 einzelne Geräte
* Mit einer gültigen ioBroker Assistenten-Lizenz sind diese Limitierungen aufgehoben (mit der Außnahme beim Alexa-Ökosystem, wo aktuell nur maximal eine Bridge unterstützt wird)
* Um matterfähige Geräte direkt an den ioBroker Matter-Controller anlernen zu können wird die ioBroker VISU App, eine ioBroker Assistenten Lizenz (https://iobroker.pro/www/pricing#assistant) sowie ein eingerichteter "Cloud IoT-Verbindung" (iot) Adapter benötigt

ioBroker VISU App Google Play: https://play.google.com/store/apps/details?id=com.iobroker.visu&hl=de&pli=1 <br>
ioBroker VISU App Apple:https://apps.apple.com/de/app/iobroker-visu/id1673095774 




