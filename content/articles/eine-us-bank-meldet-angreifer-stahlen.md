---
title: "Eine US-Bank meldet: Angreifer stahlen Sozialversicherungsnummern von Kunden, nachdem sie sich als Beschäftigte ausgegeben hatten, und forderten dann Geld"
date: "2026-12-13"
category: "Technik"
slug: "eine-us-bank-meldet-angreifer-stahlen"
summary: "Die International Bancshares Corporation, Muttergesellschaft der International Bank of Commerce, erklärte, Hacker hätten Sozialversicherungsnummern und Kontodaten einer großen Zahl ihrer Kunden gestohlen, und der Vorfall sei am 26. November entdeckt worden, nachdem ein Bedrohungsakteur das Unternehmen kontaktiert, den Besitz dieser Daten behauptet und Geld für deren Nichtveröffentlichung verlangt hatte."
cover: "/assets/covers/eine-us-bank-meldet-angreifer-stahlen.webp"
tags: ["Technik"]
---

Die International Bancshares Corporation, Muttergesellschaft der International Bank of Commerce, erklärte, Hacker hätten Sozialversicherungsnummern und Kontodaten einer großen Zahl ihrer Kunden gestohlen, und der Vorfall sei am 26. November entdeckt worden, nachdem ein Bedrohungsakteur das Unternehmen kontaktiert, den Besitz dieser Daten behauptet und Geld für deren Nichtveröffentlichung verlangt hatte. Das Unternehmen reichte eine Meldung bei der Börsenaufsicht SEC ein, über die The Record und BreachNews berichteten.

Laut der Meldung „resultierte der Vorfall aus den ausgefeilten Social-Engineering-Taktiken des Bedrohungsakteurs, der sich in der Kommunikation mit einem Beschäftigten als Personal des Unternehmens ausgab, um unbefugten Zugriff auf Bank- und Kundendaten zu erlangen". Dieser Satz ist der wichtigste Teil der Geschichte, denn er bedeutet, dass der Angriff nicht mit einem Serverfehler oder einem gestohlenen Passwort begann, sondern mit einem Anruf oder einer Nachricht, die von einem Kollegen zu kommen schien.

Die Untersuchung ergab, dass der Angreifer nicht an Kundenkonten gelangen konnte, aber einen Weg in ein externes Cloud-Konto mit Bankunterlagen fand und am 25. und 26. November Daten exfiltrierte. Die gestohlenen Daten umfassen Namen, Kontonummern, Adressen, Sozialversicherungsnummern und amtliche Ausweise.

Das Unternehmen erklärte, es gehe davon aus, dass der Bedrohungsakteur keinen Zugang mehr zu dem externen Cloud-Konto habe und auch nicht auf dem im Vorfall genutzten Weg an Bankinformationen gelangen könne. Es habe die Bundesstrafverfolgung kontaktiert und sich zur Meldung an die SEC entschieden, nachdem es zu dem Schluss gekommen sei, dass der Vorfall rechtliche, finanzielle und reputationsbezogene Folgen haben werde. Keine Hackergruppe hat die Urheberschaft beansprucht.

Ein Detail verdient Aufmerksamkeit: Die Erklärung spricht von einem „externen Cloud-Konto", die Unterlagen lagen also nicht im Kernnetz der Bank, sondern in einer getrennten Cloud-Umgebung. Diese Architektur ist verbreitet, weil sie Arbeit erleichtert und verbilligt, aber sie schafft eine zusätzliche Oberfläche, die nicht immer so streng bewacht wird wie das Kernsystem. Ein Angreifer, der am Kern scheitert, kann an der Kopie erfolgreich sein, die anderswo abgelegt wurde.

Es hilft auch zu verstehen, warum Banken diese Felder überhaupt halten. Eine Sozialversicherungsnummer ist in den USA gesetzlich erforderlich, um ein Konto zu eröffnen und Steuererklärungen abzugeben, und eine Kontonummer wird für jede Überweisung gebraucht. Die Bank kann ohne diese Daten nicht arbeiten, und der Fehler liegt nicht darin, sie zu haben, sondern darin, dass eine außenstehende Partei über ein Cloud-Konto mit einer Kopie an sie gelangte. Dieser Punkt wiederholt sich in Finanzvorfällen: Sicherungen, Analyse-Kopien und Cloud-Kopien werden oft als weniger sensibel behandelt als das Original, obwohl sie dieselben Daten enthalten.

Die gestohlene Liste ist genau das, was Finanzidentitätsbetrug nutzt: ein Name, eine Adresse, eine Kontonummer, eine Sozialversicherungsnummer und ein Ausweisdokument. Eine US-Sozialversicherungsnummer wird nur in seltenen Fällen geändert und begleitet ihren Inhaber lebenslang, was ihren Abfluss gefährlicher macht als eine Karte, die man sperren kann. Mit Kontonummer und Adresse kann ein Betrüger einen überzeugenden Anruf bei der Bank oder einer anderen Stelle bauen, die eine Verifizierung verlangt.

Auch der Zeitpunkt verdient eine Pause. Der Vorfall wurde am 26. November entdeckt, die regulatorische Meldung kam am 8. Dezember, etwa zwei Wochen später. Das Unternehmen erklärt, gemeldet zu haben, nachdem es wesentliche Folgen festgestellt habe, was dem üblichen Offenlegungsstandard entspricht. Aber die Lücke zwischen dem Tag der Entdeckung und dem Tag der Ankündigung ist die Lücke, in der Kunden ahnungslos exponiert sind, ohne ein Passwort ändern, ein Konto beobachten oder ihre Kreditauskunft sperren zu können.

Auch das Muster des Angreifers verdient Aufmerksamkeit: Diebstahl, dann eine Geldforderung für Schweigen, dann eine regulatorische Meldung. Das ist Erpressung ohne Verschlüsselung und billiger als Ransomware, weil kein System gestört werden muss und keine operative Spur bleibt, die ein Unternehmen zu schneller Reaktion zwingt. Eine Institution, die nicht zahlt, hat zwei Optionen: offenlegen und die Kosten tragen oder warten. Dieses Unternehmen entschied sich für Offenlegung.

Es hilft zu wissen, dass „Social Engineering" kein vager Begriff ist, der die Technik entlastet. Er beschreibt einen präzisen Angriff, der mit einem Anruf beginnt, der von innen zu kommen scheint, und der auf der Kenntnis von Namen und Unternehmensabläufen beruht. Die Abwehr ist keine Firewall, sondern ein Verifizierungsverfahren, das nicht dem Urteil eines Beschäftigten überlassen bleibt: eine Anfrage, die nicht über einen einzigen Kanal ausgeführt werden kann, Bestätigung über eine vorher bekannte Nummer und weniger Berechtigungen für die Personen, die nachgeahmt werden können.

Für Kunden ist der erste Schritt, Auszüge und Kreditauskünfte zu beobachten, die Kreditauskunft zu sperren, wo der eigene Bundesstaat das erlaubt, und jedem Anruf zu misstrauen, der Bestätigung von Daten oder einen Bestätigungscode verlangt. Praktisch ist auch, Sofortbenachrichtigungen für jede Kontobewegung einzuschalten und die hinterlegten Kontaktdaten bei der Bank zu prüfen, denn ein Betrüger mit Nummer und Adresse versucht oft, den Kontaktkanal zu ändern, bevor er etwas verlangt. Vor allem sollte man den Namen des Anrufers nicht als Beweis nehmen: Die Nummer auf dem Bildschirm ist heute so fälschbar wie der Name.

Automatische Übersetzung des Originals; nicht von einem menschlichen Redakteur gegengelesen. Die arabische Ausgabe ist die maßgebliche Fassung.
