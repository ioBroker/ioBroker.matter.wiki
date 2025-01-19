[[https://raw.githubusercontent.com/ioBroker/ioBroker.matter/refs/heads/main/admin/matter.png]]

Welcome to the ioBroker.matter wiki!

# Alpha Test
## Installation
A) Admin, Custom-Install "Katze", Tab "Benutzerdefiniert" und dort einfach `iobroker.matter@0.x.y` eingeben

B) SSH, cd /opt/iobroker, `npm i iobroker.matter@0.x.y`, iob upload matter 

und dann initial unter Adapter auf "+" um eine Instanz zu erzeugen (gilt für beide Varianten)

Die aktuell verfügbare Version "0.x.y" auf npm sieht man hier: https://www.npmjs.com/package/iobroker.matter


## Test Objekte und Aliase für virtuelle Devices
Im Admin Tab unter Objekte können über den Button "Objektbaum aus Json-Datei hinzufügen" die folgenden Objekte unter 0_userdata.0.States-For-Devices und alias.0.Test-Devices importiert werden, welche zu Testzwecken von virtuellen Geräten mit dem Matter Adapter verwendet werden können.
Eine Aktualisierung der Objekte / States bitte bei gestopptem Matter Adapter durchführen.

* Zuerst 0_userdata.0.States-For-Devices importieren: 
[0_userdata.0.States-For-Devices_20241227.json](https://github.com/user-attachments/files/18260829/0_userdata.0.States-For-Devices_20241227.json)


* Danach alias.0.Test-Devices importieren: 
[alias.0.Test-Devices_20241227.json](https://github.com/user-attachments/files/18260830/alias.0.Test-Devices_20241227.json)



