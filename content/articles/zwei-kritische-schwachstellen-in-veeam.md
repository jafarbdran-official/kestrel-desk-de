---
title: "Zwei kritische Schwachstellen in Veeam Service Provider Console werden vier Monate nach dem Patch aktiv ausgenutzt"
date: "2026-12-06"
category: "Schwachstellen"
slug: "zwei-kritische-schwachstellen-in-veeam"
summary: "Das kanadische Zentrum für Cybersicherheit warnte, dass Angreifer begonnen haben, zwei kritische Schwachstellen in Veeam Service Provider Console aktiv auszunutzen, einer Plattform, mit der Managed Service Provider (MSPs) Backup und Disaster Recovery für viele Kunden über einen einzigen Server betreiben."
cover: "/assets/covers/zwei-kritische-schwachstellen-in-veeam.webp"
tags: ["Technik", "Schwachstellen"]
---

Das kanadische Zentrum für Cybersicherheit warnte, dass Angreifer begonnen haben, zwei kritische Schwachstellen in Veeam Service Provider Console aktiv auszunutzen, einer Plattform, mit der Managed Service Provider (MSPs) Backup und Disaster Recovery für viele Kunden über einen einzigen Server betreiben. Veeam ist auf Backup- und Datenschutzsoftware spezialisiert, und seine Plattformen sind ein bevorzugtes Ziel für Ransomware-Banden, weil die Kontrolle über einen einzigen Server Zugang zu den Backups aller Kunden eines Providers auf einmal bedeuten kann. Veeam behob beide Schwachstellen im August, aber die aktive Ausnutzung begann etwa vier Monate nach dem Patch.

### Die Schwachstellen

Die erste, CVE-2026-58073, erreicht 9,5 von 10 auf der CVSS-v4-Skala und liegt damit im kritischen Bereich. Sie erlaubt einem nicht authentifizierten entfernten Angreifer, sich als verbundenen Agent auszugeben und dessen Zugangsdaten zu erlangen. Die zweite, CVE-2026-58072, erreicht 9,0 und ist eine Path-Traversal-Schwachstelle: Sie erlaubt einem Angreifer, Dateien an Orte auf dem Server zu schreiben, die er nie erreichen dürfte, was zu entfernter Codeausführung führen kann. Nach Angaben von Field Effect ergibt die Verkettung beider Codeausführung auf dem Server, der die Backups aller verbundenen Mandanten verwaltet.

### Wer betroffen ist und wie der Angriff funktioniert

Betroffen sind Version 9.2.1.33875 und alle früheren Builds der Version 9. Die einzige Behebung ist das Upgrade auf 9.3.0.35057 oder höher, veröffentlicht am 4. August 2026. Ein Angreifer braucht nur Netzwerkzugang zu TCP-Port 9999 und einen verbundenen Agent mit seiner Kennung, ohne jede Benutzerinteraktion, was jeden exponierten Server zu einem leichten Ziel macht.

### Warum Patchen allein möglicherweise nicht reicht

Field Effect sagt, Zertifikate, die ein Angreifer vor dem Patchen erlangt hat, können nach dem Upgrade weiterhin vertrauenswürdig sein, und es gibt keinen dokumentierten Weg, sie automatisch zu erneuern. Es rät, bei einem Server, der nach dem 4. August verwundbar blieb, von einer möglichen Kompromittierung auszugehen, den Zugang zu Port 9999, der Weboberfläche (1280) und dem Gateway (6180) zu beschränken und die Serverprotokolle bis August zurück auf ungewöhnliche Aktivität zu prüfen.

### Ein besorgniserregender Präzedenzfall

Veeams eigene Mitteilung hatte die Schwachstellen bei der Veröffentlichung durch BleepingComputer noch nicht als ausgenutzt markiert, aber das kanadische Zentrum meldete die Ausnutzung am 2. Dezember. BleepingComputer erinnert daran, dass Ransomware-Banden wie Akira und Fog zuvor eine andere Veeam-Schwachstelle in Backup & Replication (CVE-2024-40711) ausnutzten, weil der Treffer bei Backups den Datendiebstahl erleichtert und das Opfer daran hindert, sich ohne Zahlung zu erholen.

Meine Meinung: Patchen allein reicht hier möglicherweise nicht. Wenn du diese Plattform betreibst, prüfe heute die Version, gehe dann davon aus, dass Client-Zertifikate gestohlen worden sein können, und prüfe die Serverprotokolle bis August zurück. Sperre Port 9999 für jedes Netzwerk, das ihn nicht braucht. Der Unterschied zwischen einem Unternehmen, das einen solchen Vorfall übersteht, und einem, das Lösegeld zahlt, ist meist die Qualität und Isolation seiner Backups, nichts anderes.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
