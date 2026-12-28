---
title: "Microsoft warnt vor einer Exchange-Server-Zero-Day-Schwachstelle, die über Outlook Web Access ausgenutzt wird"
date: "2026-12-13"
category: "Schwachstellen"
slug: "microsoft-warnt-vor-einer-exchange-server-zero-day"
summary: "Am Sonntag hat Microsoft Gegenmaßnahmen für eine kritische Zero-Day-Schwachstelle in Exchange Server veröffentlicht, die in Angriffen auf Nutzer von Outlook Web Access (OWA) ausgenutzt wird, berichtet BleepingComputer."
cover: "/assets/covers/microsoft-warnt-vor-einer-exchange-server-zero-day.webp"
tags: ["Technik", "Schwachstellen"]
---

Die Spoofing-Schwachstelle wird als CVE-2026-145693 geführt und betrifft Exchange Server Subscription Edition (SE). Ältere Versionen wie Exchange 2016 und 2019 sind ebenfalls verwundbar, werden aber nicht mehr unterstützt und erhalten keinen Sicherheitspatch.

Microsoft erklärt, ein Angreifer könne sie durch eine speziell präparierte E-Mail ausnutzen. Öffnet der Nutzer sie in Outlook Web Access und sind bestimmte Interaktionsbedingungen erfüllt, läuft beliebiges JavaScript im Browserkontext. Das Unternehmen gibt an, die Ausnutzung sei erkannt worden.

Microsoft hat noch kein Sicherheitsupdate veröffentlicht, erklärt aber, der Exchange Emergency Mitigation Service (EEMS) wende die Gegenmaßnahme auf Exchange-SE-Servern automatisch an. Der Dienst läuft auf Postfachservern und ist auf Servern mit dieser Rolle automatisch aktiviert. Administratoren, die ihn nicht nutzen können oder abgeschottete Umgebungen betreiben, können das aktuelle Exchange On-premises Mitigation Tool (EOMT) herunterladen und das Skript in einer erhöhten Exchange Management Shell ausführen.

Das Unternehmen betont, dies sei eine Notmaßnahme und kein dauerhaftes Update, und sie schütze keine OWA-Sitzungen, die in Internet Explorer oder Edge im Internet-Explorer-Modus geöffnet sind, weil diese die Content Security Policy (CSP) nicht unterstützen, auf der der Schutz beruht.

Die Anwendung verursacht Probleme. Die OWA-Funktion zum Drucken des Kalenders funktioniert möglicherweise nicht, eingebettete Bilder werden im Lesebereich eventuell nicht korrekt angezeigt, der Integritätssatz OWACalendar.Proxy kann als fehlerhaft erscheinen und Alarme in Monitoring-Werkzeugen auslösen, und veröffentlichte Kalender können mit Fehler 500 scheitern. Microsoft rät, diese Alarme bis zur Veröffentlichung der Korrektur zu ignorieren.

Die Gegenmaßnahme ist dieselbe wie für CVE-2026-42897, eine weitere XSS-Schwachstelle, die als Zero-Day ausgenutzt und im Juni gepatcht wurde. Shadowserver verfolgt fast 5.000 internetexponierte Exchange-Server, die für Angriffe auf diese Schwachstelle verwundbar sind, überwiegend in Europa (2.148) und Nordamerika (1.553). In den letzten fünf Jahren hat CISA 20 Exchange-Schwachstellen als aktiv ausgenutzt eingestuft, 14 davon wurden von Ransomware-Banden missbraucht.

Die dauerhafte Korrektur ist noch nicht verfügbar, daher ist die Notmaßnahme die einzige Verteidigungslinie. Wer Exchange vor Ort betreibt, sollte bestätigen, dass EEMS aktiv ist, oder EOMT heute anwenden und wo möglich von nicht mehr unterstützten Versionen wechseln, denn diese bleiben ungepatcht.

Automatische Übersetzung des Originals; nicht von einem menschlichen Redakteur gegengelesen. Die arabische Ausgabe ist die maßgebliche Fassung.
