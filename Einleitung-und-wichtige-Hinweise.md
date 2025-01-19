# Anwendungsfälle des ioBroker Matter Adapters
Mit dem ioBroker Matter Adapter ist es möglich folgende Anwendungsfälle abzubilden:
* Matter-basierte Geräte können direkt mit ioBroker verknüpft und somit eingelesen / gesteuert werden
* Bereitstellung von mehreren ioBroker Geräten als eine Matter Bridge: Matter Bridges können mehrere Geräte enthalten und sind die einfachste Möglichkeit, ioBroker-Geräte in ein Matter-kompatibles Ökosystem zu integrieren.
* ioBroker stellt auf Basis von ioBroker-Geräten / ioBroker-States einzelne virtuelle Matter Geräte zur Verfügung, welche an einem Matter-kompatiblen Ökosystem angelernt werden können (Für Amazon Alexa sind zur Zeit nur Bridges möglich)

> [!IMPORTANT]  
> ## Wichtige Hinweise (Bitte dringend beachten)

* **Der Adapter kann NICHT via GitHub installiert werden**: Der Adapter muss über das ioBroker Repository (stable bzw. latest) installiert werden
* **Die Konfiguration für diesen Adapter ist **nicht** in nur einem zentralen Objekt enthalten**, wie in anderen einfachen Adaptern. Das bedeutet, dass das Löschen von Instanzobjekten oder Objektbäumen zu einer fehlerhaften Konfiguration führen kann, und das der Adapter möglicherweise von Grund auf neu konfiguriert werden muss.
* **Installieren den Adapter niemals neu, indem nur die Instanz gelöscht und wieder neu hinzugefügt wird**, wenn verbundene Geräte (z. B. auf Controller) oder verbundene Controller (z. B. auf Bridges) erhalten bleiben sollen. Wenn die Instanz gelöscht wird, werden alle verbundenen Geräte gelöscht und müssen erneut verbunden werden.
* **Verwende ein ioBroker-Backup, um die Matter Konfiguration zu sichern** und um die Matter Konfiguration wieder herzustellen. Falls eine Sicherung der Matter Konfiguration ohne Backup erstellt werden soll, muss der gesamten Objektbaum der Adapterinstanz (z.B. `matter.0`) exportiert und bei Bedarf wieder importiert werden. Dies kann eine große Anzahl von Objekten sein, abhängig von der Anzahl der Geräte und Controllern, die verbunden waren.
* Einige Objekte werden standardmäßig nicht angezeigt, da sie für den normalen Betrieb irrelevant sind. Wenn diese Objekte angezeigt werden sollen,  muss der „Expertenmodus“ im ioBroker Admin aktiviert werden. Bei diesen Objekten geht es hauptsächlich um die „Speicher“-Objekte. Bitte **nicht** ändern, es sei denn, du weißt wirklich, was du machst!

# Technische Voraussetzungen

## Hardware welche als Matter Hub (Matter Controller) verwendet werden kann:
* Google Nest-Produkte (z.B. Nest Hub (2. Generation) oder Nest Mini)
* Apple HomePod-Lautsprecher
* Amazon Echo-Geräte (z.B. Echo/Echo Dot Gen. 3,4,5 oder Echo Show)
* Samsung SmartThings Station
* Tuya Smart (SmartLife) app - keine Zusatzhardware nötig, aber Logik benötigt das Handy
* LG Thinq/TVs
* Home Assistant (Software)
* flic
Wenn threadfähige Endgeräte eingebunden werden sollen, ist eine Hardware notwendig, welche einen Thread Boarder Router integriert hat.
<br><br>
Ob eure Hardware geeignet ist, könnt ihr z.B. hier nachschauen: https://matter-smarthome.de/diese-geraete-produkte-sind-kompatibel-mit-matter/

Die folgenden Systeme funktionieren aktuell **nicht** als Controller um iobroker Geräte oder Bridges zu nutzen:
* Aqara Hub M3
* Yandex

## Netzwerk
* Euer Netzwerk muss IPv6 aktiviert haben und keine VLANs oder Systeme haben die UDP Routing unterbinden! Das gilt vom Hub zu ioBroker Host zu Handy-Apps - also alle miteinander müssen im gleichen Netzsegment sein und IPv6 unterstützen. Ob Eure externe Internetanbindung IPv6 kann ist egal - es geht ausschliesslich um Euer internes Netzwerk.
* Wer Docker nutzt muss aktuell den "Host" mode für Netzwerk nutzen - ebenfalls wegen UDP.
* Proxmox LXC gehen nur wenn der Proxmox Host eine IPv6 Adresse hat, was im Normalfall nicht der Fall ist und damit IPv6 fehlt! Proxmox geht damit am einfachsten in einer VM die IPv6 hat.

## ioBroker
* Der ioBroker Matter Adapter braucht ~160 MByte RAM und dies kann auch mit vielen Geräten oder Bridges mehr sein, sollte aber dann im Betrieb weitestgehend stabil sein.
* Ohne eine gültige [ioBroker Assistenten- oder Fernzugriffs-Lizenz](https://iobroker.pro/www/pricing#assistant) gelten folgende Limitierungen:
  * Anlegen von nur einer Bridge mit bis zu 5 Geräten in dieser Bridge
  * Anlegen von maximal 2 einzelnen Geräte
* Mit einer gültigen ioBroker Assistenten- oder FernzugriffsLizenz sind diese Limitierungen aufgehoben (mit der Ausnahme beim Alexa-Ökosystem, wo aktuell nur maximal eine Bridge pro Adapter-Instanz unterstützt wird)
* Um matterfähige Geräte direkt an den ioBroker Matter-Controller anlernen zu können wird idealerweise die ioBroker VISU App ([Android](https://play.google.com/store/apps/details?id=com.iobroker.visu&hl=de&pli=1) oder [Apple](https://apps.apple.com/de/app/iobroker-visu/id1673095774)), eine [ioBroker Assistenten- oder Fernzugriffs-Lizenz](https://iobroker.pro/www/pricing#assistant) sowie ein eingerichteter "Cloud IoT-Verbindung" (iot) Adapter benötigt. Matterfähige Geräte, welche schon im IP-Netzwerk sind (z.B. weil Sie schon über ein anderes Ökosystem angelernt wurden), können alternativ direkt über die Controller UI im Adapter angelernt werden. Auch ein anlernen übr das BLE vom ioBroker Host ohne die VISU App kann in bestimmten Fällen funktionieren, ist aber nicht so einfach wie mit der VISU App.
* Wenn die iobroker Visu App für die Gerätekopplung verwenden wird, müssen mindestens folgende Versionen verwendet werden:
  * ioBroker Visu App: v1.3.2
  * iot Adapter: v3.4.4






