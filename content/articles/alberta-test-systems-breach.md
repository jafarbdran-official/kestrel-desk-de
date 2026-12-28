---
title: "Alberta: 350.000 Menschen in Testsystemen, und Nummern, die sich nicht ändern lassen"
date: "2026-12-27"
category: "Datenlecks"
slug: "alberta-test-systems-breach"
summary: "Die Regierung der kanadischen Provinz Alberta teilt mit, am 12. Dezember sei ein Sicherheitsvorfall gemeldet worden, eine Untersuchung habe bestätigt, dass jemand ohne Erlaubnis in Regierungssysteme gelangte, Informationen stahl und einige davon online veröffentlichte, und was offengelegt sein könnte, umfasse Namen, Geburtsdaten, Adressen, Alberta-Krankenversicherungsnummern und Sozialversicherungsnummern, bei bis…"
cover: "/assets/covers/alberta-test-systems-breach.webp"
tags: ["Technik", "Datenlecks"]
---

Das Detail, das diesen Vorfall von anderen dieses Monats unterscheidet, ist die Art des Systems, in das die Angreifer eindrangen. Laut CBC vom 22. Dezember waren Ziel die Entwicklungs- und Testsysteme der Regierung, die eine Mischung aus echten und fiktiven Daten enthalten. Die Regierung sagt, die Angreifer hätten 500 Gigabyte Daten erreicht.

Dieser Satz verdient langsames Lesen, denn er beschreibt einen verbreiteten Fehler und keinen Unfall. Eine Testumgebung wird gebaut, um Systeme vor dem Livegang zu betreiben, und Entwickler brauchen realistische Daten zum Testen, also kopieren sie die Produktion. Die Kopie bleibt, wird auf weniger bewachte Server kopiert, Protokollierung, Überwachung und Patches sind dort dünner, weil es «nicht Produktion» ist. Dann zeigt sich, dass die Kopie echte Krankenversicherungs- und Sozialversicherungsnummern enthält, dass ihr Schutz schwächer ist und dass niemand hinsah.

Wer ist hier tatsächlich betroffen? Nicht nur, wer auf der Liste steht. Krankenversicherungs- und Sozialversicherungsnummern in Kanada sind keine Passwörter und ändern sich nicht, wenn sie gestohlen werden. Wer seine Nummer verlor, erklärt jahrelang, warum er seine Identität zweimal bestätigen muss, warum ein Sachbearbeiter keine Akte öffnet, warum bei jedem Kontoversuch eine Warnung erscheint. Der Schaden tritt nicht am Tag des Lecks ein, sondern jedes Mal, wenn jemand beweisen muss, dass er es ist.

Es gibt eine zweite Ebene der Betroffenheit: die Menschen, die an diesen Systemen arbeiten. Teams, die Testumgebungen bauen, werden an Lieferterminen gemessen, nicht daran, wie viele echte Felder sie in einer Datenbank ließen. Wer Produktion freigibt, gibt nicht die Testumgebung frei. Deshalb hat die Frage «wer hat echte Daten dort zugelassen» in den meisten Organisationen keinen Eigentümer, und deshalb bleibt es so.

Die Entscheidung, die ein Technik- oder Datenschutzverantwortlicher einer großen Organisation braucht, beginnt mit drei Fragen, die heute gestellt werden können. Erstens: Wie viele Kopien der Produktionsdaten existieren außerhalb der Produktion, wo sind sie, und wer erreicht sie. Zweitens: Nutzen wir Verfahren, die Daten zum Testen brauchbar halten, ohne sie echt zu halten, etwa synthetische Erzeugung, Maskierung oder Verschlüsselung, die praktisch und nicht nur theoretisch möglich sind. Drittens: Ist die Testumgebung von Überwachung, Alarmen und Sicherheitspatches erfasst wie die Produktion, oder ist sie eine dauerhafte Ausnahme.

Eine vierte Entscheidung betrifft die Benachrichtigung, und dort zeigt der kanadische Fall sein wahres Gesicht. The Globe and Mail meldete am 23. Dezember, die Betroffenen würden erst im neuen Jahr benachrichtigt, etwa drei Wochen nach Entdeckung des Vorfalls. Es mag einen legitimen verfahrensrechtlichen Grund geben, etwa die Notwendigkeit, Namen genau zu bestimmen und niemanden zu benachrichtigen, der nicht betroffen ist. Doch der zeitliche Abstand ist in solchen Fällen der Unterschied zwischen einem Bürger, der auf einen verdächtigen Anruf vorbereitet ist, und einem, der ihn annimmt.

Der Kontext, der diesen Vorfall weniger außergewöhnlich macht, als er wirkt: Eine von CBC zitierte Analyse des Datenanalyseunternehmens S2W fand, dass in der ersten Hälfte 2026 Ransomware-Infektionen von 5.984 Organisationen auf Leak-Seiten veröffentlicht wurden, 1.555 mehr als in der ersten Hälfte 2025, mit 44 neuen Gruppen im selben Zeitraum. Die Gruppe, die den Angriff auf Alberta für sich reklamiert, genannt Azur, hatte vor diesem Monat kein öffentliches Profil, reklamierte weitere Angriffe im selben Zeitraum und beschreibt sich als Kollektiv, das ausschließlich von finanziellen Interessen getrieben sei und kein Interesse an Öffentlichkeit habe.

Diese Beschreibung verdient eine Pause, denn sie verändert die Erwartung. Eine Gruppe, die keine Öffentlichkeit will, will Zahlung und muss nicht alles veröffentlichen, um Ernsthaftigkeit zu zeigen. Das heißt, das schlimmste Ergebnis ist nicht das Veröffentlichte, sondern das noch nicht Veröffentlichte.

Und wir sollten sagen, was die offiziellen Quellen nicht sagen: kein Detail zum Einstieg, nichts zur Aufenthaltsdauer der Angreifer und keine Aufschlüsselung, bei wie vielen Daten veröffentlicht wurden gegenüber wie vielen betroffen sein könnten. Die Regierung sagt, die Zahlen könnten sich ändern, was heißt: die aktuelle Zahl ist eine Schätzung, keine Zählung.

Eine einfache Frage, die jede Organisation sich heute Abend stellen kann: Wenn jemand in unsere Testsysteme eindränge, was würde er finden? In den meisten Organisationen kennt niemand die Antwort, und das ist das Problem.

Die Lehre über Alberta hinaus: Der schlechteste Ort für echte Daten ist der Ort, den niemand beobachtet, weil er «nicht Produktion» ist. Und Daten, die sich nicht ändern lassen, wie Versicherungsnummern, gehören per Entscheidung aus Testumgebungen heraus, nicht per Ratschlag.

Cover-Beschreibung (Stil 2, kein Quelltext, nur das Logo): ein kleiner Serverraum im Keller, ein Regal neben einem alten Desktop-Rechner, ein Netzwerkkabel in einer Wanddose, ohne Menschen und ohne Logos.
