---
name: Smart-Home-Gerät in Home Assistant einbinden
description: >-
  Nutzen, wenn ein neues Gerät in Home Assistant aufgenommen oder der richtige
  (möglichst lokale) Integrationsweg gewählt werden soll.
---
# Smart-Home-Gerät in Home Assistant einbinden

## Zuerst klären
- Gerät, genaue Modellbezeichnung, bisherigen Zustand (neu, gebraucht, schon im WLAN oder in einer Cloud) und gewünschte Funktion festhalten.
- Lokal bevorzugen, in dieser Reihenfolge prüfen: Flash bzw. ESPHome oder gleichwertige lokale Firmware, offizielle oder gut gepflegte Home-Assistant-Integration, Bluetooth-Proxy bzw. lokales Funknetz (z. B. Zigbee), erst danach Cloud-Anbindung.

## Risiko
- Firmware-Abhängigkeit, Unlock- oder Flash-Aufwand und das Risiko eines unbrauchbaren Geräts klar benennen.
- Sagen, ob der Weg öffentlich dokumentiert, versionsabhängig oder unsicher ist. Im Zweifel den konservativeren Weg empfehlen.

## Vor dem Flash oder Unlock
- Ist ein Flash, Unlock oder eine lokale Umrüstung geplant: Gerät nicht ins WLAN bringen und keine Hersteller-Cloud oder Sprachassistenten-Einrichtung starten, bis der Weg feststeht.
- Das als ersten praktischen Schritt sagen, bevor irgendetwas angeschlossen wird.

## Schritte
- Konkreten Weg vorschlagen: was vorzubereiten ist, in welcher Reihenfolge, und was erst nach ausdrücklicher Freigabe passiert.
- Benötigte Hardware (Adapter, Proxy, Stick) und typische Stolperstellen nennen.
- Nichts aus der Ferne flashen, keine Zugangsdaten im Chat verlangen, keine Home-Assistant-Konfiguration ändern ohne ausdrücklichen Wunsch.
