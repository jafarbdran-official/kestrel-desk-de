---
title: "Die Hintertür lädt sich bei jedem Start neu herunter: wie der Router zum schwächsten Gerät im Netz wurde"
date: "2026-12-20"
category: "Schwachstellen"
slug: "die-hintertur-ladt-sich-bei-jedem-start-neu-herunter"
summary: "Am 18. Dezember veröffentlichten die FortiGuard-Labs von Fortinet eine Analyse einer Kampagne gegen DCN-DCME-720-Gateways und Tenda-AC18-Router. Sie hätten sie im Oktober gegen Ziele in Vietnam, Brasilien, Indien, Südafrika und Indonesien beobachtet, und die Angreifer hätten eine in Go geschriebene Hintertür namens VShell installiert, so die Analyse und die Zusammenfassung der Plattform Defender Daily."
cover: "/assets/covers/die-hintertur-ladt-sich-bei-jedem-start-neu-herunter.webp"
tags: ["Technik", "Schwachstellen"]
---

Der technische Gedanke, der diese Kampagne von anderen unterscheidet, ist nicht die Hintertür, sondern ihre Art zu bleiben. Laut der Analyse lädt ein Skript namens canary.sh die zum Prozessor des Geräts passende Version herunter, legt sie in einer versteckten Datei ab und führt sie aus. Danach fügt es dem rc.local des Systems eine Anweisung hinzu, jener Datei, die beim Start ihre Befehle ausführt. Die neue Anweisung lädt das Skript selbst bei jedem Einschalten per TFTP erneut herunter.

Das heißt: Ein Neustart ist keine Behebung, sondern Teil des Infektionszyklus. Wer ein verdächtiges Gerät sieht und es neu startet, um zu einem sauberen Zustand zurückzukehren, gibt dem Angreifer eine neue Gelegenheit zum Herunterladen. Die Datei mit der Anweisung ist klein, und die Anweisung selbst wirkt in einem Netzwerkgerät nicht fremd, weil ältere Netzwerkgeräte tatsächlich auf TFTP zum Aktualisieren und Konfigurieren angewiesen sind. Darin liegt der Unterschied zwischen einer gewöhnlichen Hintertür und einer, die die legitimen Werkzeuge des Geräts gegen seinen Besitzer nutzt.

Die ausgenutzten Schwachstellen sind bekannt, und darin liegt die zweite Lehre. Die Kampagne begann mit CVE-2025-9387 in den DCN-Gateways und wechselte dann zu CVE-2023-30135 in den Tenda-Routern. Die zweite verdient einen Moment, denn laut Fortinet ist es dieselbe Schwachstelle, die unter sieben weiteren Nummern in vielen Tenda-Modellen geführt wird. Eine Organisation, die prüft, ob sie «diese Nummer» gepatcht hat, kann also Ja sagen und die Schwachstelle trotzdem nicht geschlossen haben, weil sie acht Namen trägt.

Die Funktionen der Hintertür beschreiben, was der Angreifer wirklich will: eine entfernte Befehlsshell, Dateizugriff und das Umleiten von HTTP-, TCP- und UDP-Verkehr zu Diensten im internen Netz. Vom Router wird also nichts gestohlen, er wird als Brücke benutzt. Und er ist ein idealer Ort für eine Brücke: Er kennt jedes interne Netz, niemand überwacht seinen Verkehr, und niemand fragt ihn, wohin er geht.

Die Analyse nennt die Werkzeuge verschlüsselt und mit garble verschleiert, das die Details von Go-Programmen verbirgt, die Konfiguration mit AES verschlüsselt, und 27 Befehle, darunter Befehlsausführung, Bildschirmaufnahmen, das Nachladen von Modulen in den Speicher, das Ändern von Zeitstempeln, das eigene Löschen und das Hochladen von Daten in Cloud-Speicher. Diese Liste ist keine Liste von Fähigkeiten, sondern von Prioritäten: Wer 27 Befehle schreibt, investiert Zeit, und wer Zeit investiert, plant zu bleiben.

Die Zielbranchen umfassen laut der Analyse Technologie, Fertigung, Bau, Verwaltung, Anbieter verwalteter Sicherheitsdienste, Gesundheit, Transport, Logistik und Landwirtschaft. Diese Verteilung zeigt, dass die Kampagne kein Angriff auf eine Branche war, sondern eine Suche nach exponierten Geräten. Und exponierte Geräte gibt es in jeder Branche, weil alle billige Router kaufen und ihre Verwaltungsoberfläche im Internet offen lassen.

Die Gruppe, die sich in Sicherheit wiegt, ist die Organisation, die den Router für «eine Kiste des Dienstanbieters» hält. Viele kleine Unternehmen mieten eine Leitung und erhalten ein Gerät mit der Konfiguration des Anbieters. Sie kennen das Passwort der Verwaltungsoberfläche nicht, nicht die Pflicht zum Aktualisieren und nicht den Eigentümer. Wird das Gerät infiziert, gibt es im Unternehmen niemanden, der weiß, dass es sein eigenes Gerät ist.

Die Entscheidung, die ein Netzverantwortlicher braucht, lässt sich in fünf Schritten fassen. Erstens: die Geräte an der Grenze erfassen, die kein bekanntes Modell mit Update-Zyklus sind, und klären, wer für ihre Aktualisierung zuständig ist. Zweitens: die Verwaltungsoberflächen aus dem Internet nehmen, eine Maßnahme, die die meisten dieser Kampagnen stärker bremst als jeder Patch. Drittens: rc.local auf jede Anweisung prüfen, die eine Datei per TFTP herunterlädt, denn das ist die deutlichste Signatur der Kampagne. Viertens: einen Neustart nicht als Behebung gelten lassen, sondern das Gerät ersetzen oder sein System aus einer sauberen Kopie neu installieren. Fünftens: Geräte ohne Updates als Geräte behandeln, die ersetzt werden müssen, nicht als Geräte, die man aufschieben kann. Und sechstens: die im Bericht genannten Domains und Adressen der Server blockieren und das in der Sperrliste festhalten, bevor es vergessen wird, denn die Kampagne endet nicht bei einem Gerät.

Es gibt eine Lehre über das Messen. Eine Organisation, die ihre Schwachstellen nach Nummern zählt, wird glauben, sie habe drei, und steht in Wahrheit vor einer einzigen mit acht Namen. Das richtige Maß ist nicht die Zahl der Kennungen, sondern die Zahl der Produkte, die keine Updates mehr erhalten, denn das ist die Liste, die von selbst wächst.

Was unbekannt bleibt: wie viele Geräte infiziert sind, wer hinter der Kampagne steht, ob sie noch läuft und ob DCN oder Tenda ein Update veröffentlicht haben. Die Analyse sagt nichts davon und nennt nur die Firmware-Versionen, die sie angegriffen sah. Fest steht, dass alte Router und Gateways zu Brücken in interne Netze geworden sind, dass die Hintertür sich bei jedem Start neu herunterlädt und dass ein Gerät ohne Update eine Schwachstelle ohne Ende bedeutet.

Mehr auf dieser Seite: die 22 Schwachstellen von CISA, der Ausbruch aus der ServiceNow-Sandbox und das LiteLLM-Gateway.

Auch auf Arabisch: النسخة العربية.
