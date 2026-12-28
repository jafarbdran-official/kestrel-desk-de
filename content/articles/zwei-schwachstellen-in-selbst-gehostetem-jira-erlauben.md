---
title: "Zwei Schwachstellen in selbst gehostetem Jira erlauben das Lesen von Dateien ohne Anmeldung, Ausnutzungsversuche laufen und 332 Server sind exponiert"
date: "2026-12-13"
category: "Schwachstellen"
slug: "zwei-schwachstellen-in-selbst-gehostetem-jira-erlauben"
summary: "Zwei Schwachstellen in der Jira-Version, die Organisationen auf eigenen Servern installieren, werden aktiv ausgenutzt und erlauben einem nicht authentifizierten Angreifer, geschützte Dateien innerhalb der Projektmanagement-Anwendung zu lesen."
cover: "/assets/covers/zwei-schwachstellen-in-selbst-gehostetem-jira-erlauben.webp"
tags: ["Technik", "Schwachstellen"]
---

Zwei Schwachstellen in der Jira-Version, die Organisationen auf eigenen Servern installieren, werden aktiv ausgenutzt und erlauben einem nicht authentifizierten Angreifer, geschützte Dateien innerhalb der Projektmanagement-Anwendung zu lesen. Die Schwachstellen werden als CVE-2026-21606 und CVE-2026-21607 geführt, jeweils mit 8,7 von 10 nach CVSS Version 4 bewertet, laut SecurityOnline und CyberPlux unter Verweis auf offizielle Hinweise.

Organisationen betreiben Jira auf eigenen Servern, weil sie die Kontrolle über ihre Daten behalten wollen, und oft, weil die Anwendung an interne Systeme angebunden ist. Die über solche Schwachstellen lesbaren Dateien sind keine Bilder oder beiläufigen Dokumente, sondern Konfigurationsdateien im WEB-INF-Verzeichnis, die häufig administrative Geheimnisse wie Zugangsdaten eines Single-Sign-on-Systems enthalten. Horizon3 hat diesen Punkt in seiner Analyse hervorgehoben, und er macht aus einer Datei-Lese-Schwachstelle eine Schwachstelle für das ganze Netz: Die gelesene Datei liefert den Schlüssel zu einem anderen Ort.

Atlassian hat am 17. November Korrekturen veröffentlicht; die korrigierten Versionen sind 10.3.27 und 11.3.13 oder neuer. Patchen allein reicht nicht, weil viele technische Teams das Aktualisieren von Projektmanagement-Werkzeugen aufschieben: Die Anwendung läuft, niemand beschwert sich, und ein Update wirkt in einer arbeitsreichen Phase wie ein Betriebsrisiko.

Die Kosten der Verzögerung zeigten sich schnell. Kanadas Zentrum für Cybersicherheit aktualisierte am 7. Dezember den Hinweis AV26-1166 mit dem Vermerk, dass offene Berichte auf Ausnutzungsversuche gegen beide Schwachstellen hindeuten. Am 6. Dezember fand Shadowserver 332 ungepatchte Jira-Server-IP-Adressen, die noch aus dem Internet erreichbar waren, angeführt von den USA, Iran und Deutschland, und beobachtete zudem laufende Ausnutzungsversuche auf seinen Honeypots.

Eine Frage verdient hier eine Pause: Warum sind Projektmanagement-Werkzeuge überhaupt aus dem Internet erreichbar? In den meisten Organisationen muss ein Mitarbeiter Jira nicht von jedem Ort der Welt erreichen, sondern aus einem Büro oder über ein privates Netz. Die Öffnung für alle war eine einmal aus betrieblichen Gründen getroffene Entscheidung, die nie überprüft wurde. Die aktuelle Schwachstelle macht die Kosten dieser Entscheidung sichtbar.

Die praktischen Schritte sind klar: auf 10.3.27 oder 11.3.13 oder neuer aktualisieren, den Zugriff auf den Server auf das interne Netz oder ein privates Netz beschränken und davon ausgehen, dass Geheimnisse in Konfigurationsdateien gelesen worden sein können, wenn der Server exponiert und ungepatcht war. Das bedeutet, an Single Sign-on gebundene Zugangsdaten zu ändern, geheime Schlüssel zu rotieren und Zugriffsprotokolle auf Anfragen mit ungewöhnlichen Pfaden zu prüfen.

Die tiefere Lehre ist, dass interne Arbeitswerkzeuge selbst zu Zielen geworden sind. Jira ist kein kritischer Systembestand wie eine Bank, aber es weiß, woran Teams arbeiten, wer mit wem arbeitet, und enthält manchmal Notizen und Anhänge, die nie veröffentlicht werden sollten. Wer dieses Bild liest, kann den nächsten Angriff gezielt planen und die Nachricht wählen, die der für den Server verantwortliche Ingenieur öffnen wird.

Automatische Übersetzung; nicht redaktionell geprüft. Maßgeblich ist die arabische Fassung.
