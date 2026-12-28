---
title: "Fortinet warnt vor einer kritischen, aktiv ausgenutzten Schwachstelle in FortiManager, CISA setzt Frist bis 13. Dezember"
date: "2026-12-13"
category: "Schwachstellen"
slug: "fortinet-warnt-vor-einer-kritischen-aktiv-ausgenutzten"
summary: "Fortinet hat seine Kunden davor gewarnt, dass Angreifer eine kritische Schwachstelle zur Umgehung der Authentifizierung in FortiManager und FortiAnalyzer ausnutzen, die es einem nicht authentifizierten Angreifer ermöglicht, über gezielt präparierte HTTP- oder HTTPS-Anfragen Code oder Befehle auszuführen. Die Schwachstelle wird als CVE-2026-147577 geführt und hat laut BleepingComputer vom 10."
cover: "/assets/covers/fortinet-warnt-vor-einer-kritischen-aktiv-ausgenutzten.webp"
tags: ["Technik", "Schwachstellen"]
---

Fortinet hat seine Kunden davor gewarnt, dass Angreifer eine kritische Schwachstelle zur Umgehung der Authentifizierung in FortiManager und FortiAnalyzer ausnutzen, die es einem nicht authentifizierten Angreifer ermöglicht, über gezielt präparierte HTTP- oder HTTPS-Anfragen Code oder Befehle auszuführen. Die Schwachstelle wird als CVE-2026-147577 geführt und hat laut BleepingComputer vom 10. Dezember einen Schweregrad von 9,6 von 10.

Die US-Behörde für Cybersicherheit und Infrastruktursicherheit hat die Schwachstelle in ihren Katalog bekanntermaßen ausgenutzter Schwachstellen aufgenommen und den Bundesbehörden bis zum 13. Dezember Zeit gegeben, sie zu beheben. Betroffen sind FortiManager und FortiAnalyzer in den Versionen 7.6.8, 8.0.1 und 8.0.2; Korrekturen gibt es in 8.0.3 oder neuer sowie in 7.6.9 oder neuer. Fortinet teilte mit, dass derzeit kein virtueller Patch verfügbar ist, ein vorgelagertes Firewall kann die Lücke also nicht stellvertretend für das Gerät schließen.

Dieses Detail ist das wichtigste an dem Vorfall. FortiManager ist kein gewöhnliches Gerät im Netz, sondern das Werkzeug, mit dem eine Organisation Dutzende Fortinet-Firewalls zentral verwaltet: Richtlinien, Updates, Konten und Verkehrsprotokolle. Wer die Anmeldung an der Verwaltungsoberfläche überwindet, kompromittiert nicht ein Gerät, sondern erreicht den Schlüssel, der das gesamte Netz öffnet, und kann Richtlinien ändern, Konten anlegen oder Schutzfunktionen abschalten, ohne eine Firewall direkt anzufassen.

Fortinets unmittelbare Abhilfe ist das Aktualisieren auf die genannten Versionen. Wer jetzt nicht aktualisieren kann, dem empfiehlt das Unternehmen, den Verwaltungszugriff über lokale Richtlinien auf eine Liste vertrauenswürdiger IP-Adressen zu beschränken, für alle Administratorkonten vertrauenswürdige Hosts zu konfigurieren oder den administrativen Zugriff über HTTP und HTTPS zu deaktivieren. Zusammen bedeutet das eines: die Verwaltungsoberfläche aus dem Internet unsichtbar halten, denn sichtbar ist sie ein offenes Ziel.

Hilfreich ist zu wissen, dass die Schwachstelle nach Angaben des Unternehmens intern von Theo Leleu aus dem Fortinet-Produktsicherheitsteam gefunden wurde. Große Hersteller finden viele ihrer eigenen Schwachstellen, sind aber nicht immer schneller als die Angreifer bei deren Ausnutzung. Der Unterschied zwischen einem stillen internen Fund und einem Fund nach erfolgter Ausnutzung ist der Unterschied zwischen einem Routinenupdate und einer Krise.

Das Gefährlichste an dieser Art von Vorfall ist, dass er unsichtbar ist. Nutzer merken nichts, Dienste laufen, Richtlinien sehen normal aus, denn ein Angreifer, der das Verwaltungswerkzeug kontrolliert, kann seine Spuren in den Protokollen selbst verbergen. Deshalb ist die Prüfung der Integrität administrativer Geräte wichtiger als jede andere Maßnahme und zugleich schwieriger.

Die tiefere Lehre ist, dass Netzsicherheit heute die Sicherheit der Werkzeuge ist, die das Netz verwalten. Eine Organisation kann die beste Firewall auf dem Markt kaufen und die Verwaltungskonsole, die sie steuert, hinter einem einzigen Passwort offen lassen. Das ist weniger ein technischer Fehler als ein Fehler der Prioritäten: Schutz bemisst sich daran, was die Werkzeuge schützt, nicht daran, was die Werkzeuge schützen.

Automatische Übersetzung; nicht redaktionell geprüft. Maßgeblich ist die arabische Fassung.
