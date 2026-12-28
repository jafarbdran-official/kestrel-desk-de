---
title: "Electrolux: Ein bösartiges Skript lief dreieinhalb Monate, und das Unternehmen fand es am Weihnachtstag"
date: "2026-12-27"
category: "Datenlecks"
slug: "electrolux-australia-checkout-skimming"
summary: "Der schwedische Hausgerätehersteller Electrolux erklärte am Sonntag, 27. Dezember, rund 18.000 Kunden könnten von einem Cyberangriff betroffen sein, der ihre Daten einschließlich Kartendaten aus fünf australischen Onlineshops gestohlen habe, so Reuters und die australische Nachrichtenagentur AAP."
cover: "/assets/covers/electrolux-australia-checkout-skimming.webp"
tags: ["Technik", "Datenlecks"]
---

Das Unternehmen erklärte, es untersuche einen Vorfall „mit einem bösartigen Skript", das ohne Genehmigung „unter Nutzung eines Zugangs eines unserer Drittanbieter" platziert worden sei, das Skript habe Kunden auf ein nicht genehmigtes Formular umgeleitet, das Name, E-Mail- und Postanschrift, Telefonnummer und Kartendaten abfragte, und die Daten könnten zwischen dem 1. September und dem 25. Dezember „durch den bösartigen Dritten betrügerisch gesammelt" worden sein.

Das Unternehmen erklärte, es habe das Problem, das vor allem Shops für Ersatzteile und Zubehör betraf, am Samstag behoben, die Seiten liefen seither einschließlich Zahlung, es seien zusätzliche Sicherheitsmaßnahmen eingeführt und die Überwachung erhöht worden, man werde betroffene Kunden kontaktieren, sobald die Kontaktdaten geklärt seien, und riet ihnen, Kartenabrechnungen zu prüfen und sich bei verdächtigen Buchungen an ihre Bank zu wenden.

Die wichtigste Zahl ist nicht 18.000, sondern die Dauer: 1. September bis 25. Dezember. Das Skript lief etwa dreieinhalb Monate, durch eine ganze Einkaufssaison, und wurde erst am Weihnachtstag entdeckt, an dem Teams mit weniger Personal arbeiten. Daraus folgt die Frage, die jeder Verantwortliche stellen sollte: Was hat die Zahlungsseite all die Zeit überwacht?

Die technische Voraussetzung ist hier kein Fehler der Shop-Software, sondern ein Lieferantenverhältnis. Laut Erklärung wurde das Skript mit einem Zugang platziert, den ein Zulieferer hält, das heißt, die Tür wurde nicht von außen aufgebrochen, sondern aus der Lieferkette heraus geöffnet. Solcher Zugang erscheint nicht in Protokollen fremder Anmeldungen, weil es eine legitime Anmeldung mit einem legitimen Konto ist, und er erscheint nicht in der Firewall-Prüfung, weil es kein Angriff auf die Firewall ist. Er erscheint nur, wenn jemand beobachtet, was auf der Zahlungsseite geladen wird, nicht wer ins Netz kommt.

Was den Fall schwerer macht als seine Größe, ist, dass das Skript keine Datenbank stahl, sondern abfing, was der Kunde in diesem Moment eintippte. Der Unterschied zählt: Eine Datenbank wird einmal gestohlen und die Tür geschlossen, ein gefälschtes Formular arbeitet weiter, solange jemand hineinschreibt, und sammelt Karte um Karte.

Wer ist tatsächlich exponiert? Wer in einem der fünf Shops kaufte und in diesem Zeitraum mit Karte zahlte, wahrscheinlich ein Kunde, der ein Ersatzteil für ein altes Gerät sucht, jemand, der über eine Suche zum Shop kommt und nicht über Werbung, der vielleicht nie zuvor bei dem Unternehmen gekauft hat und nicht zurückkehren wird. Wer hält sich für exponiert und ist es nicht? Wer ein Electrolux-Gerät bei einem anderen Händler kaufte, und wer „Electrolux" las und annahm, das ganze Weltunternehmen sei betroffen, während die Erklärung die australischen Shops und den Ersatzteilservice betrifft.

Bemerkenswert ist, dass der Vorfall in einer zusammenhängenden australischen Welle liegt: Reuters berichtete, Kmart und Aldi hätten in derselben Woche getrennte Angriffe gemeldet, das Innenministerium sei auf mehreren Online-Diensten getroffen worden, und Woolworths habe Anfang Dezember Angriffe erlitten, die Verteilung und Filialen störten und zur Schließung des Online-Dienstes zwangen. Wer einen solchen Vorfall als Einzelfall behandelt, verpasst den Punkt, dass Angreifer dasselbe Skript gleichzeitig auf vielen Seiten testen.

Die Entscheidung, die ein Verantwortlicher eines arabischen Onlineshops treffen sollte, lässt sich in vier Punkten fassen. Erstens beobachten, was auf der Zahlungsseite selbst geladen wird, nicht nur wer ins Netz kommt, denn diese Angriffsart arbeitet innerhalb der Seite. Zweitens Lieferantenzugang auf das Minimum begrenzen und nach Arbeitsende entziehen, denn ein alter, noch aktiver Lieferantenzugang ist eine offene Tür unter legitimem Namen. Drittens jede Änderung der Zahlungsseite automatisch mit einer Referenzkopie vergleichen, denn ein Skript, das auf ein anderes Formular umleitet, ist eine erkennbare Änderung, wenn jemand vergleicht. Viertens die Zahlung regelmäßig von außen testen, also kaufen wie ein Kunde und beobachten, wohin die Daten gehen, denn ein interner Test sieht nicht, was der Browser sieht. Hinzu kommt eine Vertragsklausel mit jedem Lieferanten: wer Zugang hat, zu welchem Teil, wann er entzogen wird und wer die Kosten eines Vorfalls trägt, wenn sein Zugang genutzt wird, denn ein Unternehmen, das nicht weiß, wer seine Tür öffnet, kann sie nicht schließen.

Für den Kunden sind die konkreten Schritte: die Kartenabrechnung der letzten vier Monate auf eine unbekannte Buchung prüfen, sofort die Bank informieren, eine neue Karte verlangen, wenn er in diesem Zeitraum in einem dieser Shops zahlte, und einer Nachricht misstrauen, die Details einer alten Bestellung nennt, denn wer die Karte sammelte, sammelte Name, Anschrift und Telefon mit.

Was wir noch nicht wissen: wie viele der 18.000 tatsächlich zahlten, ob die Daten veröffentlicht wurden oder beim Angreifer liegen, welcher Lieferant den Zugang hielt und ob ihm gesagt wurde, dass sein Konto genutzt wurde. Das Unternehmen erklärt, die Untersuchung dauere an.
