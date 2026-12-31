---
title: "ZeroTier: Eine Zero-Day-Lücke in einer alten Plattform könnte die Netzwerkschlüssel von Kunden in die Hände eines Angreifers gebracht haben"
date: "2026-12-31T23:05:50+03:00"
category: "ثغرات وبرمجيات"
slug: "zerotier-controller-keys-breach-recreate-networks"
summary: "ZeroTier, ein Anbieter virtueller Netzwerke, teilte mit, am 21. Dezember unbefugten Zugriff auf seine Systeme entdeckt zu haben; vorläufige Ergebnisse datieren den Zugriff zwischen dem 18. und 22. Dezember, er umfasste das interne Netz, Datenbanken und begrenzte Abrechnungsdaten"
cover: "/assets/covers/zerotier-controller-keys-breach-recreate-networks.webp"
tags: ["ZeroTier", "virtuelle Netzwerke", "Controller-Schlüssel", "Zero-Day", "unbefugter Zugriff", "Infrastruktur", "Zwei-Faktor-Authentifizierung"]
---

ZeroTier, ein Anbieter virtueller Netzwerke, teilte mit, am 21. Dezember unbefugten Zugriff auf seine Systeme entdeckt zu haben; vorläufige Ergebnisse datieren den Zugriff zwischen dem 18. und 22. Dezember, er umfasste das interne Netz, Datenbanken und begrenzte Abrechnungsdaten sowie möglicherweise Coderepositorien. Im Update vom 26. Dezember erklärte das Unternehmen, die erste Ursachenanalyse deute auf eine bis dahin unbekannte Zero-Day-Schwachstelle in der Codebasis von Legacy Central hin, die inzwischen gepatcht sei.

Das Unternehmen ergänzte, es habe alle Zugangsdaten und Sicherheitsschlüssel rotiert, neue Server bereitgestellt, die Überwachung verstärkt und arbeite mit externen Forensikern und Strafverfolgungsbehörden. The Hacker News berichtete am 31. Dezember über die Einzelheiten, SC Media und CyberInsider am 28. und 25. Dezember.

Der wichtigste Satz der Mitteilung ist der über die Schlüssel. Das Unternehmen erklärte, der Akteur «hätte zugreifen können» auf die bei ZeroTier gehosteten Controller-Schlüssel, es könne nicht bestätigen, ob zugegriffen wurde, es gebe keine Hinweise darauf, und man beobachte Indikatoren. Diese Formulierung sollte man langsam lesen: Sie ist weder Dementi noch Bestätigung, sondern das Eingeständnis, dass der Schlüssel in Reichweite lag.

Warum ist dieser Schlüssel so wichtig? In einem ZeroTier-Netz ist der Controller die Instanz, die entscheidet, welches Gerät aufgenommen wird. Wer den Controller-Schlüssel hat, kann die Netzkonfiguration eines Kunden ändern und ein unbefugtes Gerät hinzufügen. Der Angreifer muss also nicht die Firewall des Kunden durchbrechen, sondern nur ein Gerät in einem Netz registrieren, dem alle darin ohnehin vertrauen.

Deshalb bat das Unternehmen Kunden, ihre Netze neu zu erstellen und alle Geräte zu migrieren, die Zwei-Faktor-Einrichtung zurückzusetzen und neu zu registrieren sowie Konten auf unbekannte Geräte, Administratoren oder Einstellungen zu prüfen. Der technische Grund: Die ID eines Netzes lässt sich nicht ändern, ein bestehendes Netz lässt sich nicht neu verschlüsseln, der einzige Weg ist ein neues Netz mit gleichen Einstellungen und das Verschieben der Geräte. Das Unternehmen erhöhte die Netzgrenzen, damit alt und neu während der Migration parallel laufen können.

Auch die Abgrenzungen des Unternehmens zählen, weil sie den Schaden eingrenzen. Gehostete Root-Server seien unberührt, da separat verwaltet. Selbst gehostete Controller seien unberührt, da ihre Schlüssel nie bei ZeroTier lagen. Der Verkehr durch die Netze sei Ende-zu-Ende verschlüsselt und für das Unternehmen nicht lesbar. Die Software und das Protokoll ZeroTier One seien unberührt, es sei kein Angriff auf die Lieferkette des Codes. Was möglicherweise abfloss, ist nicht der Inhalt der Kommunikation, sondern die Mitgliedschaft im Netz.

Das ist der Unterschied, den der Leser festhalten sollte: Bei vielen Vorfällen besteht die Gefahr im Lesen von Daten, hier im Aufnehmen eines neuen Geräts in ein internes Netz. Ein aufgenommenes Gerät liest nicht zwingend mit, was durch das Netz läuft, kann aber Dienste erreichen, die dem Netz vertrauen: Admin-Oberflächen, Fileserver, Kamerasysteme, industrielle Steuerungen, weil diese Systeme nicht fragen, wer man ist, sondern aus welchem Netz man kommt.

Die technische Voraussetzung verdient einen Moment: Die Lücke lag nicht im Protokoll und nicht in der Verschlüsselung, sondern in der «alten» Codebasis einer Webplattform. Die Schicht, die den Angreifer zu den Schlüsseln brachte, war eine alte Seite, die weder aktualisiert noch entfernt wurde, während die Aufmerksamkeit ganz beim modernen Produkt lag. Das Muster wiederholt sich: Systeme, die «niemand mehr nutzt», bleiben verbunden, fallen aus dem Inventar und bleiben der Einstieg.

Wer ist also tatsächlich betroffen? Nicht jeder, der das Netz einmal nutzte, sondern jede Organisation, die gehostete Controller als dauerhaftes Verbindungsgewebe nutzt: kleine Büros, die Filialen verbinden, Dienstleister, die Netze für viele Kunden verwalten, und womöglich Verbindungen zwischen Betriebs- oder Überwachungssystemen. In Sicherheit wiegt sich, wer sagt, sein Verkehr sei verschlüsselt, was stimmt, aber vergisst, dass Verschlüsselung den Inhalt schützt, nicht die Mitgliedschaft.

Die Entscheidung des Verteidigers beginnt mit der Klassifizierung dessen, was man hält. Verbindet das Netz Admin-Oberflächen oder Betriebsgeräte, ist der Controller kein Verwaltungsdienst, sondern der Schlüssel zu allem im Netz, und so zu behandeln. Die praktischen Schritte: Netze und Geräte erfassen, neue Netze erstellen und Geräte verschieben statt nur ein Passwort zu ändern, Zwei-Faktor neu registrieren und dann Mitgliedsprotokolle auf Geräte prüfen, die zwischen dem 18. und 22. Dezember erschienen und heute nicht mehr da sind.

Eine tiefere Frage ist vor dem nächsten Vorfall zu klären: Soll der Schlüssel zu Ihrem Netz bei jemand anderem liegen? Das Unternehmen sagt, selbst gehostete Controller seien unberührt, weil die Schlüssel nie bei ihm lagen. Das macht Hosting zu einer Sicherheits- und nicht zu einer Bequemlichkeitsentscheidung, und wer sensible Systeme über ein gehostetes Netz verbindet, akzeptiert, dass die Vertrauenswurzel außerhalb der eigenen Mauern liegt. Das ist in Ordnung, wenn die Entscheidung bewusst fällt; das Risiko liegt darin, sie unbewusst zu treffen.

Die Lehre, die sich in jedem solchen Vorfall wiederholt: Wenn ein Anbieter sagt, er «könne nicht bestätigen», dass Ihre Schlüssel gestohlen wurden, ist die richtige Antwort nicht, auf die Bestätigung zu warten, sondern auf der Möglichkeit zu handeln. Ein Schlüssel, der bei anderen liegen könnte, ist ab heute nicht mehr Ihr Schlüssel.

Beschreibung (Stil 2, ohne Text der Quelle, nur das Logo): eine abstrakte Netzwerkkarte auf dunklem Bildschirm mit verbundenen Knoten und leuchtenden Linien, ohne Personen und ohne Logos.
