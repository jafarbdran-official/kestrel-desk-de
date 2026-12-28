---
title: "Siebzehn Stunden von einer Lücke im Build-Werkzeug bis zu Kundendatenbanken: was in ScyllaDB Cloud geschah"
date: "2026-12-24"
category: "Unternehmenssicherheit"
slug: "siebzehn-stunden-von-einer-lucke-im"
summary: "Zwischen dem 16. und 19. Dezember 2026 drang ein Angreifer in die Entwicklungs-, CI/CD- und Produktionsumgebungen der Plattform ScyllaDB Cloud ein, erreichte gespeicherte Datenbankpasswörter von Kunden und las Daten aus mehreren Clustern. Die veröffentlichte Bilanz: elf betroffene Kunden, Exfiltration bei einer kleinen Gruppe von Clustern, keine Hinweise auf Manipulation der Daten."
cover: "/assets/covers/siebzehn-stunden-von-einer-lucke-im.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Der Einstieg war keine Lücke in der Datenbank selbst, sondern in einem internen Überwachungsdienst. Laut NebuSec, dem untersuchenden Unternehmen, nutzte der Angreifer eine Server-Side-Request-Forgery-Lücke (SSRF) in einem aus dem Internet erreichbaren Endpunkt eines Build-Monitoring-Dienstes, erlangte darüber ein Jenkins-Administrator-Token und zog daraus alle dort gespeicherten Zugangsdaten.

Zuvor hatte er den leichteren Weg versucht: Anmeldeversuche bei Diensten Dritter, darunter CRM, Supportplattform und SSO-Anbieter. Sie scheiterten, was den Einbruch auf den internen Dienst lenkte, also jene Komponente, die meist weniger bewacht wird, weil man sie für innen liegend hält.

Vom Jenkins-Token bewegte sich der Angreifer seitwärts, klonte private GitHub-Repositories und erreichte die Produktions-Kontrollschicht innerhalb von 17 Stunden. Dort lagen die gespeicherten Datenbankpasswörter der Kundencluster, der Schlüssel zu den Daten selbst.

Da ScyllaDB-Cluster nur Verbindungen von freigegebenen Adressen annehmen, war das Auslesen nicht unmittelbar möglich. Der Angreifer fügte Firewall-Regeln hinzu, die nur seine eigenen Server zuließen, und zwar für jeden Zielcluster einzeln. Die Kontrolle funktionierte genau wie entworfen; der Angreifer stand innerhalb des Entwurfs.

Entdeckt wurde der Vorfall am 18. Dezember, als das Unternehmen die neuen Firewall-Regeln im Cloud-Konto eines Kunden bemerkte. Es deaktivierte den genutzten Produktionsschlüssel, blockierte die Adressen und entfernte Zugriffe, Regeln und die aus Jenkins entnommenen Zugangsdaten.

Am 19. Dezember kam der Angreifer zurück, mit Zugangsdaten, die aus Jenkins entfernt, aber anderswo nie widerrufen worden waren. Dieses Detail ist die wichtigste Lehre: Ein Zugangsmittel aus dem System zu entfernen, aus dem es gestohlen wurde, ist kein Widerruf. ScyllaDB führte eine zweite Eindämmungsrunde durch und rotierte Secrets der Kontrollschicht, Dienst-Secrets, SSH-Passwörter, Plattform- und Datenbank-Zugangsdaten, CRM- und Support-Zugangsdaten sowie die virtuellen Maschinen der Datenbankknoten.

Am 20. Dezember stellte das Unternehmen eine korrigierte Version des Build-Monitor-Hosts bereit, nicht mehr aus dem Internet erreichbar, und erklärte, nur Scylla Cloud sei betroffen und keine Release-Dateien manipuliert. Am 21. Dezember bestätigte NebuSec, dass der vom Angreifer angelegte Hintertür-IAM-Benutzer neutralisiert sei, mit inaktivem Zugriffsschlüssel und Deny-All-Richtlinien.

Was erreicht wurde, geht weit über Kundendaten hinaus: Zugangsdaten, privater Quellcode, Kundenpasswörter und Secrets, Produktionsschlüssel, Terraform-State-Dateien, Geschäftsdaten und CI-Token. Diese Ausbeute bedeutet, dass der Vorfall nicht mit dem Rotieren eines Passworts endet, sondern mit der Prüfung von allem, was dieses Token berühren konnte.

Die zweite Lehre: Intern ist keine Sicherheitseigenschaft. Der Überwachungsdienst war nie für die Öffentlichkeit gedacht, aber ein Endpunkt war erreichbar, und das genügte. Die meisten großen Einbrüche der letzten Jahre begannen nicht an der Tür, die alle bewachen, sondern an einem kleinen Werkzeug, das etwas anderes beobachten sollte.

Die dritte Lehre betrifft Kunden. Der Rat des Unternehmens war konkret: Zugangsdaten aller Datenbanken rotieren, ihre Nutzung seit dem 16. Dezember prüfen, unbekannte IP-Adressen aus Allowlists entfernen und jede Berechtigung, Rolle oder jeden Benutzer löschen, den der Kunde nicht selbst angelegt hat.

Der Fall hinterlässt eine bessere Frage als die, ob ein Anbieter kompromittiert wurde: Was konnte der Einbruch erreichen? Ein Cloud-Datenbankanbieter hält keine Melderegister und keine Kartennummern, aber er hält, was die Daten seiner Kunden öffnet: Passwörter, Schlüssel und State-Dateien. Das ist der eigentliche Preis jeder Plattform, die ein anderer betreibt.
