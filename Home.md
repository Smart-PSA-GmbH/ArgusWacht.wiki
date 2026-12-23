<!-- Copyright (c) 2026 Smart PSA GmbH -->
<!-- SPDX-License-Identifier: MIT -->

# ArgusWacht – Handbuch

ArgusWacht wertet Anmeldungen, Anwendungsereignisse und Ausfälle im eigenen Netz aus. Die Zentrale verwaltet Server, Regeln, Lernprofile und Benachrichtigungen. Sie kann auch freigegebene externe Server über SSH überwachen.

**Zum Ausprobieren** genügt die [lokale Demo](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Demo). Sie zeigt Beispieldaten ohne Verbindung zu Zielservern oder GroupAlarm.

## Zentrale starten

Zuerst die [Anforderungen und Netzwerkverbindungen](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Anforderungen) und die [Datenschutz-Checkliste](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Datenschutz) durchgehen. Anschließend einen Installationsweg wählen.

| Gewünschter Betrieb | Anleitung | Webverwaltung beim ersten Start |
| --- | --- | --- |
| Container auf einem Server, einer VM oder einem Raspberry Pi | [Docker Compose](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Docker-Compose) | HTTPS auf der privaten Host-IP, Port 8788 |
| Systemdienst unter Linux, Windows oder macOS | [Installationsassistent](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Installation) | Lokal auf dem Server, Port 8787 |
| Manueller Start aus dem Quellcode | [Zentrale manuell starten](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Server#zentrale-manuell-starten) | Lokal auf dem Server, Port 8787 |
| Server und Freigaben als Datei pflegen | [Statische Serverliste](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Serverliste) | [Lokale Verwaltung oder HTTPS im LAN](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Serverliste#verwaltung-im-lan-für-die-manuelle-einrichtung) |

Die Befehle mit `go`, `examples/` oder `docker compose` beziehen sich auf das [Projektverzeichnis](https://github.com/Smart-PSA-GmbH/ArgusWacht). Die Links zu `127.0.0.1` gelten für die lokale Standardinstallation. Bei Docker die HTTPS-Adresse der Zentrale verwenden.

## Ersten Server verbinden

1. [Server hinzufügen](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Server) und je Ziel einen Zugangsweg wählen. Beim [SSH-Direktzugriff](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/SSH) verbindet sich die Zentrale mit einem Lesekonto. Ein [lokaler Sammler](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Sammler) läuft auf dem Ziel und verbindet sich mit der Zentrale.
2. In der **Übersicht** die [laufenden Dienste und Lesepfade](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Dienste) prüfen. **Erkannt · aus** zeigt einen vorhandenen Dienst. Erst **Überwacht** bestätigt den erfolgreichen Abruf der Quelle.
3. Unter **Ereignisse** die ersten Meldungen prüfen. Den Versand bis zur Kontrolle der Regeln und Empfänger ausgeschaltet lassen.

| Welche Quelle soll hinzukommen? | Anleitung |
| --- | --- |
| SSH, sudo, Windows-Anmeldungen, Fail2Ban und IPBan | [SSH-Schlüssel und sudo](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/SSH#ssh-schlüssel-und-sudo-unter-linux) · [Sammler je Quelle](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Sammler#einzelne-sammler) |
| Nginx oder Apache hinter einem Proxy | [Webprotokolle und Besucheradresse](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Nginx-und-Apache) |
| Anwendung oder Identitätsdienst | [Anwendungsereignisse und Keycloak](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Anwendungen-und-Keycloak) |
| MQTT-Broker, Container oder Cluster | [Mosquitto](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/MQTT-Docker-Kubernetes#mqtt-mit-mosquitto) · [Docker Events](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/MQTT-Docker-Kubernetes#docker-events) · [Kubernetes-Audit](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/MQTT-Docker-Kubernetes#kubernetes-audit) |

## Alarme einrichten und prüfen

| Aufgabe | Anleitung |
| --- | --- |
| Fehlversuche, Kontoübernahmen und Ausfälle beurteilen | [Alarmregeln und Schwellen](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Alarmregeln) · [Ausfallzeiten](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Alarmregeln#serverausfälle-und-gestoppte-dienste) |
| Warnungen an einen Chat und kritische Alarme an die IT-Bereitschaft senden | [GroupAlarm-Flows einrichten](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/GroupAlarm) |
| Ein Gerät im WLAN koppeln und den Empfang testen | [Android und iPhone](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Android-und-iPhone) · [Testnachrichten](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Android-und-iPhone#mitteilungen-testen) |
| Quell-IP, zeitlichen Verlauf oder Versandbeleg prüfen | [Sicherheitsvorfälle](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Sicherheitsvorfaelle) |
| Verbindungsfehler beheben und Daten sichern | [Betrieb und Fehlersuche](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Betrieb) · [Aufbewahrungsfristen](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Sicherheitsvorfaelle#aufbewahrung-der-sicherheitsvorfälle) |

## Lokale Analyse verstehen

Die [Verhaltensanalyse](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Verhaltensanalyse) lernt wiederkehrende Zugriffsmuster pro Server. Für dienstübergreifende Auswertungen lassen sich [Konten verknüpfen](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Verhaltensanalyse#konten-über-mehrere-dienste-verknüpfen) und mit [Active Directory, LDAP oder Keycloak](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Kontoverzeichnisse) abgleichen. Der optionale [Ereignis-Transformer](https://github.com/Smart-PSA-GmbH/ArgusWacht/wiki/Ereignis-Transformer) bewertet Abfolgen von Aktionen. Dort sind auch das synthetische Demomodell und das Training mit eigenen Daten beschrieben.

**Grenzen im Pilotbetrieb.** Ein Hinweis muss geprüft werden. Der Monitor sperrt keine Konten oder Adressen. Eine HTTP-Annahme bestätigt nur die Rückmeldung des Endpunkts. Empfang und Alarmierung der IT-Bereitschaft vor Ort gesondert testen.
