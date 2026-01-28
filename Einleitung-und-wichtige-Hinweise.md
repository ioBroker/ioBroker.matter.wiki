# Anwendungsfälle des ioBroker Matter Adapters
Mit dem ioBroker Matter Adapter ist es möglich folgende Anwendungsfälle abzubilden:
* Matter-basierte Geräte können direkt mit ioBroker verknüpft und somit eingelesen / gesteuert werden
* Bereitstellung von mehreren ioBroker Geräten als eine Matter Bridge: Matter Bridges können mehrere Geräte enthalten und sind die einfachste Möglichkeit, ioBroker-Geräte in ein Matter-kompatibles Ökosystem zu integrieren.
* ioBroker stellt auf Basis von ioBroker-Geräten / ioBroker-States einzelne virtuelle Matter Geräte zur Verfügung, welche an einem Matter-kompatiblen Ökosystem angelernt werden können (Für Amazon Alexa sind zur Zeit nur Bridges möglich)

> [!IMPORTANT]  
> # Wichtige Hinweise (Bitte dringend beachten)

* **Der Adapter kann NICHT via GitHub installiert werden**: Der Adapter muss über das ioBroker Repository (stable bzw. latest) installiert werden
* **Die Konfiguration für diesen Adapter ist **nicht** in nur einem zentralen Objekt enthalten**, wie in anderen einfachen Adaptern. Das bedeutet, dass das Löschen von Instanzobjekten oder Objektbäumen zu einer fehlerhaften Konfiguration führen kann, und das der Adapter möglicherweise von Grund auf neu konfiguriert werden muss.
* **Installieren den Adapter niemals neu, indem nur die Instanz gelöscht und wieder neu hinzugefügt wird**, wenn verbundene Geräte (z. B. auf Controller) oder verbundene Controller (z. B. auf Bridges) erhalten bleiben sollen. Wenn die Instanz gelöscht wird, werden alle verbundenen Geräte gelöscht und müssen erneut verbunden werden.
* **Verwende ein ioBroker-Backup, um die Matter Konfiguration zu sichern** und um die Matter Konfiguration wieder herzustellen. Falls eine Sicherung der Matter Konfiguration ohne Backup erstellt werden soll, muss der gesamten Objektbaum der Adapterinstanz (z.B. `matter.0`) exportiert und bei Bedarf wieder importiert werden. Dies kann eine große Anzahl von Objekten sein, abhängig von der Anzahl der Geräte und Controllern, die verbunden waren.
* Einige Objekte werden standardmäßig nicht angezeigt, da sie für den normalen Betrieb irrelevant sind. Wenn diese Objekte angezeigt werden sollen,  muss der „Expertenmodus“ im ioBroker Admin aktiviert werden. Bei diesen Objekten geht es hauptsächlich um die „Speicher“-Objekte. Bitte **nicht** ändern, es sei denn, du weißt wirklich, was du machst!

# Technische Voraussetzungen

## Hardware welche als Matter Hub (Matter Controller) verwendet werden kann
Je nach Ökosystem benötigt man unbedingt einen Hub um ioBroker Geräte über Matter zu nutzen, damit es funktioniert. Dies ist vor allem bei Google, Amazon und SmartThings der Fall. Apple benötigt ab iOS 18 (und theoretisch Tuya, aber besser Finger weg lassen) keinen Hub. Wer Thread-basierte Matter-Geräte nutzen möchte, benötigt ggf. Hubs, die auch Thread unterstützen. Das sind nicht alle Hubs!

* Google Nest-Produkte (z.B. Nest Hub (2. Generation) oder Nest Mini)
* Apple HomePod-Lautsprecher
* Amazon Echo-Geräte (z.B. Echo/Echo Dot Gen. 3,4,5 oder Echo Show)
* Samsung SmartThings Station
* Tuya Smart (SmartLife) app - keine Zusatzhardware nötig, aber Logik benötigt das Handy
* LG Thinq/TVs
* Home Assistant (Software)
* Flic (Wenn threadfähige Endgeräte eingebunden werden sollen, ist eine Hardware notwendig, welche einen Thread Boarder Router integriert hat)
<br><br>
Ob eure Hardware geeignet ist, könnt ihr z.B. hier nachschauen: https://matter-smarthome.de/diese-geraete-produkte-sind-kompatibel-mit-matter/

Die folgenden Systeme funktionieren aktuell **nicht** als Controller um iobroker Geräte oder Bridges zu nutzen:
* Aqara Hub M3
* Yandex

## Matter Thread Border Router
Wenn Matter Geräte eingebunden werden sollen, welche Thread verwenden (Matter over Thread), dann muss ein Thread Border Router oder ein Open Thread Border Router (OTBR) vorhanden sein.

Thread Border Router
Auf dieser Seite erhaltet ihr eine Übersicht, welche Geräte als Border Router verwendet werden können https://matter-smarthome.de/en/overview-products-compatible-with-matter/ wenn der Filter "Border Routern" gesetzt ist

Open Thread Border Router (OTBR)
Siehe Kapitel [Open Thread Border Router](#open-thread-border-router-otbr)


## Netzwerk
* Euer Netzwerk muss IPv6 aktiviert haben und keine VLANs oder Systeme haben die UDP Routing unterbinden! Das gilt vom Hub zu ioBroker Host zu Handy-Apps - also alle miteinander müssen im gleichen Netzsegment sein und IPv6 unterstützen. Ob Eure externe Internetanbindung IPv6 kann ist egal - es geht ausschliesslich um Euer internes Netzwerk.
* UDP-Kommunikation: Matter nutzt primär UDP für Discovery (MDNS) und die Kommunikation danach. Das bedeutet, dass zwischen allen beteiligten Systemen – sei es der ioBroker-Host, das Handy oder Matter-Hubs – "freie" UDP-Kommunikation notwendig ist. Dies bedeutet keine Firewalls oder Netzwerk-Segmentierung dürfen im Weg sein! Ein Netzwerk mit mehreren VLANs oder Segmenten muss MDNS und UDP routing unbedingt zulassen.
* Docker: Wenn Docker verwendet wird, muss der “Host-Netzwerk”-Modus genutzt werden oder ein MacVlan-Setup für das Netzwerk erstellt werden, damit UDP-Broadcasts den Adapter erreichen.
* Proxmox LXC gehen nur wenn der Proxmox Host eine IPv6 Adresse hat, was im Normalfall nicht der Fall ist und damit IPv6 fehlt! Proxmox geht damit am einfachsten in einer VM die IPv6 hat.

## ioBroker
* Der Adapter arbeitet generell lokal - der iot Adapter und damit eine Cloud Connection (ioBroker Assistenten- oder Fernzugriffs-Lizenz) wird benötigt wenn man die iobroker Visu App nutzt um Matter Geräte initial mit dem Controller zu pairen. Sobald die Geräte für den Controller gepaired sind - oder man das ohne Visu App macht - wird keine Lizent benötigt.
* Ohne eine gültige [ioBroker Assistenten- oder Fernzugriffs-Lizenz](https://iobroker.pro/www/pricing#assistant) gelten folgende Limitierungen:
  * Anlegen von nur einer Bridge mit bis zu 5 Geräten in dieser Bridge
  * Anlegen von maximal 2 einzelnen Geräte
* Mit einer gültigen ioBroker Assistenten- oder FernzugriffsLizenz sind diese Limitierungen aufgehoben. Wir haben uns entschieden eine IoT Lizenz zu fordern um das Projekt und die kontinuierliche weitere Entwicklung des Matter Adapters und auch den Support des Projektes sicherzustellen. (Im Matter Adapter stecken mehrere Jahre unentgeltliche Entwicklungsarbeit und der Standard wird aktiv weiterentwickelt!)
* Um matterfähige Geräte direkt an den ioBroker Matter-Controller anlernen zu können wird idealerweise die ioBroker VISU App ([Android](https://play.google.com/store/apps/details?id=com.iobroker.visu&hl=de&pli=1) oder [Apple](https://apps.apple.com/de/app/iobroker-visu/id1673095774)), eine [ioBroker Assistenten- oder Fernzugriffs-Lizenz](https://iobroker.pro/www/pricing#assistant) sowie ein eingerichteter "Cloud IoT-Verbindung" (iot) Adapter benötigt. Matterfähige Geräte, welche schon im IP-Netzwerk sind (z.B. weil Sie schon über ein anderes Ökosystem angelernt wurden), können alternativ direkt über die Controller UI im Adapter angelernt werden. Auch ein anlernen übr das BLE vom ioBroker Host ohne die VISU App kann in bestimmten Fällen funktionieren, ist aber nicht so einfach wie mit der VISU App.
* Wenn die iobroker Visu App für die Gerätekopplung verwenden wird, müssen mindestens folgende Versionen verwendet werden:
  * ioBroker Visu App: v1.3.2
  * iot Adapter: v3.4.4
* Wenn die Matter Instanz (mit Controller nutzung) von einem Host auf einen anderen Host verschoben wird, dann kann es sein das es etwas dauert (durchaus 5-20minuten) bis sich alle Nodes wieder korrekt verbunden haben. Der Controller versucht immer zuerst die bisher genutzten Verbindungsadressen zu nutzen, um zum Gerät zu verbinden, die ggf. durch den Host wechsel ungültig geworden sind (ipv6 fe80 ...), bevor er die Geräte neu sucht. Auch die Geräte finden den Controller ggf. nicht selbst wegen der geänderten Host Adresse, bis sich der Controller wieder mit den Geräten verbunden hat.
* Der ioBroker Matter Adapter braucht ~160 MByte RAM und dies kann auch mit vielen Geräten oder Bridges mehr sein, sollte aber dann im Betrieb weitestgehend stabil sein.


# Allgemeine Vorraussetzungen
* Eine Instanz des Adapters ist an einen Host (aka IP) gebunden. Mehrere Instanzen erfordern ein Multi-Host-Setup.
* Stelle sicher, dass IPv6 im Netzwerk aktiviert ist und der Host, auf dem dieser Adapter verwendet wird, eine IPv6-Adresse hat.
  * Wenn LXC-Container in Proxmox verwendet werden, ist dies so gut wie **nicht** gegeben, da Proxmox-Hosts normalerweise nicht für IPv6 konfiguriert sind! Eine Lösung ist im [Wiki](https://github.com/ioBroker/ioBroker.matter/wiki/Troubleshooting) beschrieben
* Stelle sicher, dass UDP-Pakete zwischen den Geräten, der mobilen App, den Hubs und dem Host, auf dem der Adapter verwendet wird, fließen können!
  * Stellen vor allem sicher, dass **keine** VLANs verwendet werden, da UDP normalerweise nicht zwischen VLANs geroutet werden! Oder finden heraus, wie der Router konfigurieren werden muss, dass er dies zulässt (Fritz Box! funktioniert damit nicht!)
  * Wenn ioBroker in einem Docker-Container verwendet wird, stelle sicher, dass der **Host-Modus** verwendet wird, damit UDP-Pakete zwischen den Containern und dem Host fließen können. Der Bridged-Netzwerkmodus funktioniert nicht mit UDP-Paketen!

### Voraussetzungen für die Bereitstellung von ioBroker-Geräten als Matter Bridges oder Geräte
Wichtig: Um mehr als 5 Bridged Devices oder zusätzliche separate Devices oder Bridges anlegen zu können, müuss eine ioBroker Assistenten- oder FernzugriffsLizenz vorhanden sein und die Zugangsdaten müssen in den Einstellungen vom Matter Adapter eintragen sein! Mit dem Erwerb einer Lizenz unterstütz du das ioBroker Team bei der Weiterentwicklung von ioBroker und Matter. Die Matter Controller-Nutzung ist nicht eingeschränkt.

* Die Bridges und Geräte, die der ioBroker Adapter zur Verfügung stellt, sind nicht offiziell von der Matter Organisation zertifiziert. Dies bedeutet, dass sie nur in Ökosystemen funktionieren, die es erlauben eine Verbindung mit nicht zertifizierten Geräten herzustellen.
  * Für Google können zusätzliche Schritte notwendig sein - siehe https://github.com/project-chip/matter.js/blob/main/docs/ECOSYSTEMS.md#google-home-ecosystem
  * **Aqara Hub M3** und **Yandex** erlauben derzeit (ab November 2024) keine Kopplung von „nicht zertifizierten Geräten“!
* Jedes Ökosystem hat unterschiedliche Grenzwerte für Geräte pro Bridge und dergleichen. Wenn also eine große Anzahl von Geräten (es gibt Testergebnisse bis zu 64, die zumindest bei Apple, Google und - etwas seltsam - Amazon funktionieren sollten) in einer Bridge zu Problemen führt, versuche bitte, sie auf mehrere Bridges aufzuteilen. 

### Voraussetzungen für die Verwendung von Matter-Geräten in ioBroker (auch bekannt als „Matter Controller“)
* Wenn Matter Thread basierte Geräte mit dem ioBroker Matter Controller verunden werden sollen, wird ein ein Thread Border Router (TBR) im Netzwerk benötigt. Unter https://github.com/project-chip/matter.js/blob/main/docs/ECOSYSTEMS.md stehen weitere Informationen über die Ökosysteme und deren Thread-Unterstützung zur Verfügung. Weitere Informationen über Thread und auch darüber, wie ein eigenen TBR hinzugefügt werden kann, sind unter https://github.com/project-chip/matter.js/blob/main/docs/USAGE_THREAD.md dokumentiert.
* Wenn ioBroker auf einem linuxbasierten Betriebssystem installiert ist und es Verbindungsprobleme mit Thread-basierte Matter Geräten gibt, optimiert bitte die IP-v6 Konfiguration mittels der Anleitung unter [Troubleshooting](https://github.com/ioBroker/ioBroker.matter/wiki/Troubleshooting)
* Am einfachsten ist die Erstinbetriebnahme von Matter Geräten mit der „ioBroker Visu App“ möglich, welche das Bluetooth Low Energy (BLE) des Mobilgeräts nutzt. Alternativ kann auch das BLE Ihres ioBroker-Hosts verwendet werden, hier muss sich aber das Matter Gerät in der BLE-Reichweite des ioBroker Hosts befinden. Für die Nutzung der ioBroker Visu-App wird ein ioBroker Pro Account mit einer aktiven ioBroker Assistenten- oder Fernsteuerungslizenz benötigt.


## Open Thread Border Router (OTBR)
Hinweis: Diese Kapitel ist noch eine lose Sammlung an Informationen und muss noch verfeinert werden

### Hardware OTBR
Verwendung des USB-Sticks https://www.adafruit.com/product/5199 und dort OpenThread Firmware drauf geflasht.
Die Firmware kann hier bezogen werden: https://developer.nordicsemi.com/nRF_Connect_SDK/doc/1.9.99-dev1/matter/openthread_rcp_nrf_dongle.html. Then flash the firmware to the USB stick (for the above USB stick you just to copy the file to the stick after plugging it with "reset" button pressed).


Zusätzlich muss in einer VM (geht auch mit nem eigenen Raspi oder so) OpenThread installiert.
Anleitung dafür alles unter https://openthread.io/guides/border-router/raspberry-pi?hl=de

Es gibt auch Geräte wie https://store-eu.gl-inet.com/de/products/gl-s20-iot-gateway-thread-border-router oder den GL-S200 die das "out of the box" machen aber mit Import und so halt bei etwas über 100 EUR landen dafür aber idealerweise direkt funktionieren.


### Anlernen von Matter-over-Thread Geräte mit einem OTBR
Aktuell ist die Verwendung von einem OTBR + ioBroker VISU App zum anlernen von Matter-over-Thread Geräten (noch) nicht möglich. In diesem Fall muss man die BLE Funktion im ioBroker Matter Controller (siehe Screenshot) / ioBroker Host verwenden und das Matter-over-Thread Gerät muss dann auch in der Nähe des ioBroker Hosts (der das BLE bereitstellt) sein.
![grafik](https://github.com/user-attachments/assets/28cc5695-fa7d-47f6-8e18-7c62513d4ff4)

# Community Anleitungen
- Matter ohne Cloud und Assistent mit Ikea: https://forum.iobroker.net/topic/83697/matter-ohne-cloud-und-assistent-mit-ikea
- Matter over Thread/Matter over Wlan Voraussetzung: https://forum.iobroker.net/topic/83705/matter-over-thread-matter-over-wlan-voraussetzung
