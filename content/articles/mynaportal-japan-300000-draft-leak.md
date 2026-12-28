---
title: "Japan: Daten von 300.000 Menschen aus Mynaportal geleakt, und meist sind es nie eingereichte Anträge"
date: "2026-12-27"
category: "Datenlecks"
slug: "mynaportal-japan-300000-draft-leak"
summary: "Die japanische Digitalagentur gab am 25. Dezember bekannt, dass Daten von rund 300.000 Menschen aus dem Regierungsportal Mynaportal geleakt sein könnten, nach unautorisiertem Zugriff auf das Online-Antragssystem und den One-Stop-Dienst zur Firmengründung. In ihrer offiziellen Erklärung teilte die Agentur mit, die Zahlen könnten sich mit fortschreitender Untersuchung ändern, die betroffenen Dienste seien am 19."
cover: "/assets/covers/mynaportal-japan-300000-draft-leak.webp"
tags: ["Technik", "Datenlecks"]
---

Das Detail, bei dem man innehalten sollte, ist die Herkunft der geleakten Daten. Die Agentur erklärt, was geleakt sein könnte, sei ein Teil der Antragsdaten zu kommunalen Diensten und Firmengründungen, konkret «als der Antrag unvollendet abgebrochen wurde». Daten also, die Menschen eingaben und dann verließen, die Seite schlossen oder den letzten Schritt nicht abschlossen, blieben auf dem Server gespeichert, und die unbefugte Partei erreichte sie.

Die veröffentlichten Zahlen: rund 300.000 Namen und Adressen, die nationale Identifikationsnummer My Number von etwa 9.000 Menschen und eine Bankkontonummer bei etwa 11.000, E-Mail-Adressen und Telefonnummern werden noch gezählt. Informationen wie Einzahlungsbeträge seien nicht geleakt, und Konten zum Empfang öffentlicher Gelder seien nicht betroffen.

Man sollte diese Zahlen im Kontext lesen: Rund 87 Millionen Menschen sind im System registriert, nach Agence France-Presse unter Berufung auf Digitalminister Toshiharu Furukawa, die Betroffenen sind also ein kleiner Teil einer großen Basis. Das verkleinert den Vorfall nicht, zeigt aber, dass der Schaden nicht im Umfang liegt, sondern in der Art des Feldes: eine nationale Identifikationsnummer und ein Bankkonto in einer Akte, die nie vollendet wurde.

Die technische Voraussetzung ist hier keine obskure Schwachstelle, sondern eine Designentscheidung. Das System hält den Antragsentwurf auf dem Server, damit der Nutzer zurückkehren kann, was für sich genommen ein Vorteil ist. Das Problem ist, dass der Entwurf sensible Felder enthält, die Identifikationsnummer und die Kontonummer, und dass seine Aufbewahrungsdauer weder am Willen des Inhabers noch an einem echten Bedarf hängt. Ein Angreifer muss nicht in die zentrale Datenbank einbrechen, wenn alte offene Pfade dieselben Kopien tragen.

Was nicht getroffen wurde, ist der beruhigende Teil der Erklärung: Das Portal selbst, das System der Krankenversicherungskarte und das Steuer- und Renteninformationssystem seien nicht kompromittiert, und die Netztrennung zwischen Antragssystem und diesen Systemen erscheint in der veröffentlichten Grafik. Das heißt, die segmentierte Architektur begrenzte die Ausbreitung, und gebrochen ist die Frontschicht und die Anträge.

Wer ist tatsächlich betroffen? Drei Arten. Der Antragsteller, der nie fertig wurde: Seine Daten liegen ohne sein Wissen, und er weiß vielleicht nicht, dass er betroffen ist, weil aus seiner Sicht nie etwas eingereicht wurde. Wer abgeschlossen hat: Seine Daten liegen im Hauptsystem, das Risiko ist geringer, solange der Schutz dort hält. Und die Kommunalverwaltung, die die Anträge erhält: Die Daten wurden in ihrem Namen erhoben, und der Schaden zeigt sich im öffentlichen Vertrauen in ihre Dienste, nicht nur in ihren Systemen.

Ein praktischer Schritt für Betroffene: Die geleakten Daten erlauben laut Agentur nicht, Steuer- oder Rentenunterlagen allein mit der Identifikationsnummer abzurufen, wohl aber überzeugende Mail im Namen der Agentur. Die Agentur sagte ausdrücklich, sie frage keine Passwörter oder Kartendaten per Mail oder Telefon ab, und dieser Satz ist es, den man sich merken sollte, wenn ein Anruf «Daten aktualisieren» will.

Die Entscheidung, die ein Verantwortlicher eines digitalen Behördendienstes braucht, passt in fünf Punkte. Erstens: Behalten wir sensible Felder in Antragsentwürfen oder erheben wir sie erst im letzten Schritt, wenn der Antrag vollständig ist, denn ein nicht gespeichertes Feld kann nicht leaken. Zweitens: Haben wir eine Löschfrist für abgebrochene Entwürfe, 24 Stunden oder sieben Tage, oder bleiben sie für immer. Drittens: Ist der Frontend-Pfad von den sensiblen Datenbanken isoliert, oder genügt eine Abfrage. Viertens: Überwachen wir Anomalien in Anträgen, denn mehrere Fehler an einem Tag waren ein Signal, das vor der Entdeckung verfügbar war. Fünftens: Benachrichtigen wir tatsächlich Betroffene und jene, die nicht wissen, dass sie betroffen sind, denn die Benachrichtigung schließt jemanden ein, der glaubt, nie etwas eingereicht zu haben.

Eine Dimension davon betrifft die arabische Region stärker als Japan: Viele arabische Regierungen haben Dienste auf einheitliche Portale verlagert, viele dieser Portale behalten Antragsentwürfe, und viele erheben die Identifikationsnummer im ersten Schritt, bevor geprüft wird, ob der Antrag überhaupt zulässig ist. Die Frage, die Mynaportal aufwirft, lautet: Wissen wir, wie viele abgebrochene Entwürfe mit Identifikationsnummern gerade auf unseren Servern liegen, und wer sie erreichen kann.

Und wir sollten sagen, was die Erklärung nicht sagt: Die Agentur hat nicht erklärt, wie der Angreifer hineinkam, wer er war und ob es eine bekannte Schwachstelle oder gestohlene Zugangsdaten waren. Die Erklärung nennt laufende Untersuchungen und verspricht Aktualisierungen, ohne endgültige Zahl der Betroffenen. Fest steht, dass die Dienste seit dem 19. Dezember stillstehen, dass das Eingeständnis sechs Tage nach der Abschaltung kam und dass die Zahlen vorläufig sind.

Die Lehre über Japan hinaus: Das Schlimmste an einem Leck ist nicht das Gestohlene, sondern das ohne Grund Aufbewahrte. Ein nie eingereichter Antrag ist kein Behördenvorgang und sollte nicht als solcher behandelt werden.

Cover-Beschreibung (Stil 2, kein Quelltext, nur das Logo): ein Bildschirm in einem geschlossenen Büro, ein Antragsformular halb geöffnet, ein Cursor am letzten Schritt, ohne Menschen und ohne Logos.
