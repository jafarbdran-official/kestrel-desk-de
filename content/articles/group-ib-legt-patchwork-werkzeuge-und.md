---
title: "Group-IB legt Patchwork-Werkzeuge und die BADNEWS-Malware offen, die gegen Regierungs- und Telekommunikationsziele in Pakistan eingesetzt wurden"
date: "2026-12-06"
category: "Schwachstellen"
sections: ["Cyberkrieg"]
slug: "group-ib-legt-patchwork-werkzeuge-und"
summary: "Forscher von Group-IB haben zwei offene Verzeichnisse gefunden, die von Patchwork betrieben werden, einem Bedrohungsakteur mit Indien-Bezug. Die Dateien zeigen, wie die Gruppe Angriffe auf Regierungs-, Telekommunikations- und Internetdienstanbieter-Netzwerke in Pakistan und Nachbarländern durchführt."
cover: "/assets/covers/group-ib-legt-patchwork-werkzeuge-und.webp"
tags: ["Technik", "Schwachstellen"]
---

Forscher von Group-IB haben zwei offene Verzeichnisse gefunden, die von Patchwork betrieben werden, einem Bedrohungsakteur mit Indien-Bezug. Die Dateien zeigen, wie die Gruppe Angriffe auf Regierungs-, Telekommunikations- und Internetdienstanbieter-Netzwerke in Pakistan und Nachbarländern durchführt. Group-IB schreibt die Aktivität mit hoher Konfidenz Patchwork zu und sagt, es habe nur öffentlich verfügbare Daten verwendet und keine Zugangskontrollen umgangen.

### Was die Verzeichnisse enthielten

Das erste enthielt Hunderte Skripte für Aufklärung, Anmeldedaten-Angriffe und Ausnutzung, dazu Logs, Paketmitschnitte und Android-Pakete. Das zweite enthielt zwei Passwortlisten, die auf eine einzige pakistanische Organisation zielten. Mehr als vier von fünf Passwörtern waren Variationen des Organisationsnamens, was auf vorhersehbares Erraten und nicht auf geleakte Anmeldedaten hindeutet.

Die Betreiber bauten einen betrügerischen IMAP-Dienst, um Roundcube-Anmeldedaten abzufangen, und ein Skript, um Roundcube-Sitzungscookies zu fälschen. Sie zielten außerdem auf Zimbra, Control Web Panel, GeoServer, WordPress-Plugins und Cisco Smart Install. Group-IB fand keine Belege dafür, dass die Fälschungsversuche eine authentifizierte Sitzung erzeugten, bestätigte aber, dass die Betreiber Konfigurationsdaten von einem Netzwerkgerät und Anwendungsdaten von exponierten Diensten erlangten.

### Infektionskette

Die Phishing-E-Mails kommen von kompromittierten Postfächern und tragen ein passwortgeschütztes RAR-Archiv mit einer bösartigen LNK-Datei. Die Datei führt einen verschleierten PowerShell-Befehl aus, der eine PDF-Köderdatei zeigt, oft ein echtes Dokument aus einem kompromittierten Postfach, lädt eine legitime signierte ausführbare Datei und eine bösartige DLL herunter und erstellt eine geplante Aufgabe, die jede Minute unter Namen läuft, die Google- und Microsoft-Updates imitieren.

Die DLL entschlüsselt BADNEWS und führt es nur im Arbeitsspeicher aus. BADNEWS sammelt den Computernamen, die Maschinen-GUID, Firmware-Details, öffentliche IP und Land und meldet sich dann über HTTPS POST. Es kann Befehle ausführen, Verzeichnisse auflisten, Dateien hoch- und herunterladen, Screenshots machen und Tastatureingaben protokollieren. Die C2-Server antworteten während der Analyse mit leeren Antworten, was darauf hindeutet, dass die Betreiber interessante Opfer serverseitig auswählen.

### Empfehlungen

Group-IB rät, die veröffentlichten Domains und IP-Adressen zu blockieren, auf geplante Aufgaben zu achten, die jede Minute aus C:\Users\Public oder C:\Windows\Tasks laufen, passwortgeschützte Archive mit LNK-Dateien zu prüfen, exponierte Mailserver und Netzwerkgeräte zu patchen und Mehrfaktor-Authentifizierung gegen Password-Spraying durchzusetzen. Eine Referenz in den Dateien zeigt Interesse an einer Organisation und beweist keine Kompromittierung.

Meine Meinung: Das Gefährliche ist, dass der Köder auf kompromittierten Postfächern und echten gestohlenen Dokumenten aufsetzt, sodass die Nachricht legitim aussieht. Mehrfaktor-Authentifizierung und gepatchte Mailserver schließen einen Großteil dieser Tür.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
