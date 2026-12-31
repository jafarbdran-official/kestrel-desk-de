---
title: "Taiwan: eine staatliche Datenplattform verlor 458.000 Haushaltsdatensätze über eine API, nicht über einen gehackten Server"
date: "2026-12-31T15:04:02+03:00"
category: "تسريبات البيانات"
slug: "taiwan-mydata-api-bypass-household-records"
summary: "Das taiwanische Ministerium für Digitales teilte am 29. Dezember mit, rund 458.986 Haushaltsdatensätze, das sind 4,6 Prozent der Haushalte des Landes, seien möglicherweise unrechtmäßig von seiner staatlichen Plattform MyData heruntergeladen oder eingesehen worden; der genutzte We"
cover: "/assets/covers/taiwan-mydata-api-bypass-household-records.webp"
tags: ["Taiwan", "MyData", "staatliche Daten", "Melderegister", "Schnittstelle", "Identitätsprüfung", "künstliche Intelligenz"]
---

Das taiwanische Ministerium für Digitales teilte am 29. Dezember mit, rund 458.986 Haushaltsdatensätze, das sind 4,6 Prozent der Haushalte des Landes, seien möglicherweise unrechtmäßig von seiner staatlichen Plattform MyData heruntergeladen oder eingesehen worden; der genutzte Weg sei gesperrt und der Vorfall nach dem Cybersicherheitsverwaltungsgesetz als Stufe 3 eingestuft worden.

Laut Ministerium wurde am 16. Dezember um 16:20 Uhr ein ungewöhnlicher Anstieg des Zugriffsaufkommens festgestellt, eine Untersuchung deutete auf eine mögliche Datenoffenlegung hin, der Fall wurde innerhalb einer Stunde der Cybersicherheitsbehörde und der Exekutive gemeldet, und es wurden Maßnahmen zur Unterbindung des Angriffs ergriffen. Die Angreifer hätten KI-Werkzeuge genutzt und den Datenverkehr über eine Internetadresse in San Jose in Kalifornien geleitet, um die Identitätsprüfung zu umgehen, und dann über eine Programmierschnittstelle, die die Meldedatenbank des Innenministeriums mit der Plattform verbindet, Melde- und Personalausweisdaten abgerufen.

Der zentrale Punkt des Ministeriums: Weder die Plattform noch das Melderegister seien direkt kompromittiert worden, vielmehr sei die Schnittstelle zwischen beiden missbraucht worden. Die möglicherweise offengelegten Daten beschränkten sich auf die Felder einer Meldebescheinigung und umfassten keine Finanzdaten wie Karten- oder Kontonummern, auch keine Telefonnummern, E-Mail-Adressen oder Social-Media-Konten.

MyData ist eine staatliche Plattform, über die Bürger ihre bei Behörden gespeicherten Daten einsehen und herunterladen sowie deren Weitergabe bei Anträgen und Verfahren freigeben können, statt Papiere zum Schalter zu tragen. Ihr Kernwert ist, dass der Schlüssel zu den eigenen Daten in der Hand des Bürgers liegt. Der Vorfall zeigt, dass genau dieser Schlüssel zum Ziel wurde.

Die technische Voraussetzung ist kein Fehler der Datenbank, sondern der Schicht davor: der Prüfung, ob der Anfragende die Person ist, der die Daten gehören. Steht vor der Schnittstelle eine automatisierte Prüfung, die Ausweisnummer, Geburtsdatum und Namen abfragt, muss man die Datenbank nicht knacken, sondern nur tausendfach richtig antworten. KI-Werkzeuge machen diese Wiederholung schnell und anpassungsfähig, weshalb die Prüfung, die vor zwei Jahren genügte, heute nicht mehr genügt.

Daher die Menge. 458.986 Datensätze in kurzer Zeit sind keine Handarbeit, sondern Automatisierung: aufeinanderfolgende Anfragen, die dem System jeweils legitim erscheinen und deren Anomalie erst in der Summe sichtbar wird. Das Ministerium erkannte es nicht an einem verdächtigen Login, sondern an einem Sprung im Nutzungsvolumen. Gerettet hat die Lage die Überwachung der Rate, nicht die Überwachung des Fehlers.

Wer ist also tatsächlich betroffen? Die genannte Zahl zählt Haushalte, nicht Personen, und das ist ein großer Unterschied. Ein Haushaltsdatensatz betrifft eine Wohnung und umfasst in der Regel ihre Mitglieder mit Ausweisnummern, Verwandtschaftsverhältnissen und Anschrift. Werden die Daten einer fünfköpfigen Familie abgerufen, sind fünf Menschen betroffen, darunter Kinder und ältere Eltern, die die Plattform nie genutzt haben und nicht wissen, dass es sie gibt. In Sicherheit wiegt sich, wer sich nie angemeldet hat, während seine Daten im System lagen, weil jemand anderes im Haushalt es nutzte.

Der Vorfall hat zudem eine Rechenschaftsebene, die nicht weniger zählt. Die Taipei Times zitierte den Fraktionschef der Regierungspartei mit der Forderung nach einer strikten Untersuchung, nach Verantwortlichkeit und schnellem Eingreifen der Justiz, sowie den Generalsekretär der Oppositionsfraktion mit der Frage, wo die jährlichen Cybersicherheitsbudgets des Ministeriums geblieben seien; das System habe im September und erneut im November Sicherheitstests bestanden, ohne dass der Fehler erkannt wurde. Abgeordnete verlangten Entschädigungen nach dem Datenschutzgesetz unter Verweis auf einen Artikel, der Schadensersatz festlegt.

Diese Beobachtung zu den Tests ist für Verteidiger die wichtigste. Einen Sicherheitstest zu bestehen heißt, dass der Test nichts gefunden hat, nicht dass das System sicher ist. Ein Test eines menschlichen Teams gegen eine Liste bekannter Schwächen simuliert keinen automatisierten Angreifer, der tausende Eingaben pro Stunde probiert. Zu messen ist daher nicht die Zahl der Tests, sondern ob an der Grenze anomalies Verhalten erkannt wird, wer den Alarm liest und wie lange es bis zur Entscheidung dauert.

Auch die Benachrichtigung wurde auf eine erklärungswürdige Weise entschieden. Das Ministerium versandte keine SMS, keine E-Mails und keine Messenger-Hinweise und erklärte ausdrücklich, es werde das nicht tun, weil die offengelegten Daten ohnehin keine Kontaktdaten enthalten und weil eine Welle von Benachrichtigungen selbst zum Phishing-Kanal von Betrügern würde. Stattdessen richtete es eine offizielle Abfrageseite auf einer Regierungsdomain ein, die der Bürger selbst aufruft und in die er Ausweisnummer, Namen und Geburtsdatum eingibt. Das ist die richtige Konstruktion: eine Benachrichtigung, die sich nicht nachahmen lässt.

Der Preis ist, dass die Last beim Einzelnen liegt. Wer keine Nachrichten verfolgt, erfährt es nicht, und wer Links misstraut, ignoriert es, was nur akzeptabel ist, wenn die offizielle Seite bekannt, leicht erreichbar und über alle anderen verfügbaren Kanäle angekündigt ist. Das Ministerium veröffentlichte die Adresse und bat die Öffentlichkeit um Vorsicht, das ist das Minimum.

Die Lehre reicht über Taiwan hinaus: Ein Melderegister weiß, wo Sie wohnen und mit wem, und es ist nach Ihrer Nummer das Wertvollste, was ein Staat über Sie besitzt. Der Vorfall musste es nicht aufbrechen, sondern nur 458.986 Mal höflich fragen. Wer heute einen staatlichen Dienst auf einer Schnittstelle baut, sollte die Prüfung davor als den Tresor selbst behandeln und messen, was herauskommt, nicht was hineingeht.

Beschreibung (Stil 2, ohne Text der Quelle, nur das Logo): ein Flur in einem Behördengebäude bei Tageslicht mit einem geschlossenen Serviceschalter und einem leeren Stuhl davor, ohne Personen und ohne Logos.
