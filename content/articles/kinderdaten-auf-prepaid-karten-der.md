---
title: "Kinderdaten auf Prepaid-Karten: der Zahlungsdienstleister, den niemand nennen will"
date: "2026-12-17"
category: "Technik"
slug: "kinderdaten-auf-prepaid-karten-der"
summary: "Am 12. Dezember teilte ein externer Kartenprozessor HyperJar mit, dem Anbieter von Prepaidkarten für unter 16-Jährige, die mit dem Konto eines Elternteils verbunden sind, dass Kundendaten kompromittiert worden seien. Das Unternehmen setzte Kartenzahlungen und Überweisungen aus und schrieb am 14. Dezember allen Kunden eine E-Mail."
cover: "/assets/covers/kinderdaten-auf-prepaid-karten-der.webp"
tags: ["Technik"]
---

Am 12. Dezember teilte ein externer Kartenprozessor HyperJar mit, dem Anbieter von Prepaidkarten für unter 16-Jährige, die mit dem Konto eines Elternteils verbunden sind, dass Kundendaten kompromittiert worden seien. Das Unternehmen setzte Kartenzahlungen und Überweisungen aus und schrieb am 14. Dezember allen Kunden eine E-Mail. Wie viele Menschen betroffen sind, hat es nicht gesagt, und den betroffenen Prozessor hat es nicht genannt.

Die betroffenen Daten, wie das Unternehmen gegenüber The Register bestätigte und wie die Kopien der E-Mail bei den Kunden zeigen: Namen, Post- und E-Mail-Anschriften, Telefonnummern und einige Kartendaten, die laut der E-Mail Kartennummer und Ablaufdatum umfassen. HyperJar sagt, es gebe keine Hinweise auf Zugriff auf CVV oder PIN, und das Geburtsdatum eines Kindes sei nicht unter den Daten.

Diese letzte Beruhigung verdient einen zweiten Blick. Die E-Mail argumentiert, weil das Geburtsdatum nicht betroffen sei, könnten die Daten eines Kindes „nicht als einem Kind zugehörig identifiziert werden“. Das mag innerhalb mancher Systeme gelten, bedeutet aber wenig, wenn die Daten Name, Anschrift und eine Kartennummer eines Kindes sind, ausgegeben unter einem Produkt, das für Kinder gebaut wurde. Die Verbindung liegt in der Natur des Produkts, nicht in einem Geburtsdatumsfeld.

### Was eine Kartennummer ohne CVV noch wert ist

Der fehlende CVV senkt das Risiko; er setzt es nicht auf null. Eine Kartennummer mit Ablaufdatum genügt für manche Versuche ohne Karte bei Händlern, die den Code nicht erzwingen, und genügt für überzeugendes Targeting: eine Nachricht mit Namen und Nummer, die um „Bestätigung“ weiterer Angaben bittet. Und weil die Karteninhaber hier Kinder sind, ist die tatsächlich anvisierte Person der Elternteil, der Konto und E-Mail-Adresse hält.

Die Geldseite ist von der Datenseite getrennt, und diese Unterscheidung zählt. Guthaben auf HyperJar-Konten liegen bei einem regulierten E-Geld-Institut und sind nicht betroffen, so das Unternehmen, und nicht autorisierte Zahlungen werden voll erstattet. Eine Erstattung bringt keine Daten zurück, die bereits abgeflossen sind.

### Wie ein Prozessor überhaupt fällt

Ein Prozessor ist keine einzelne Kiste. Dahinter stehen Händler-APIs, Verwaltungspanels, gebündelte Zahlungsdateien, die nach Zeitplan bewegt werden, und Unterprozessoren für je einen Teil der Kette. Jedes Glied ist eine Tür, und die meisten bekommen nie die Sicherheitsprüfung, die die kundenseitige Oberfläche erhält. Wird ein Prozessor kompromittiert, erhält der Angreifer nicht die Daten eines Händlers. Er erhält eine Tabelle, die Karte, Händler und Datum verbindet.

Der spanische Fall trägt auch eine halbe gute Geschichte. Redsys erklärte, keine betrügerischen Aktivitäten infolge des Vorfalls festgestellt zu haben, während Presseberichte von betrügerischen Zahlungsversuchen im Wert von 200 bis 300 Millionen Euro sprachen, die erkannt und blockiert wurden. Erkennen und Blockieren ist der Unterschied zwischen einer gemanagten Panne und einer, die zu direkten Verlusten wird.

### Ein Prozessor, alles dahinter

Die Mitteilung nennt den Prozessor nicht, und es gibt keinen technischen Grund, ihn zurückzuhalten. Doch der Vorfall steht diese Woche nicht allein. Am 11. Dezember meldeten drei Fluggesellschaften Pannen durch einen Einbruch bei einem gemeinsamen Zahlungsdienstleister, APEXX: Ryanair mit rund 500.000 Kunden, Jet2 mit etwa 75.000 und Virgin Atlantic mit rund 100. In Spanien meldete Redsys, der wichtigste Zahlungsprozessor des Landes, einen Angriff, den er am 30. November entdeckte, und lokale Berichte nannten rund 500.000 Karten, 397.000 nationale und 103.000 internationale.

Das ist das Muster. Der Händler härtet seine eigene Tür, der Prozessor hält Daten für Tausende Händler, und fällt ein Prozessor, fallen Marken mit nichts Gemeinsamem mit ihm. Verbraucher erhalten dann drei oder vier Entschuldigungsmails in derselben Woche von Firmen, die sie nicht miteinander verbinden können.

### Speziell Daten von Minderjährigen

Daten über Minderjährige wiegen anders, weil Missbrauch erst Jahre später auftaucht. Ein Kind prüft keinen Kontoauszug, liest keine Kreditauskunft und merkt nicht, dass sein Name für ein Konto benutzt wurde. Der Schaden zeigt sich, wenn es einen Kredit oder einen Telefonanschluss beantragt und eine Spur findet, die es nicht gelegt hat. Deshalb brauchte die leiseste Zeile der E-Mail, die das unberührte Geburtsdatum nennt, eine längere Erklärung statt einer Klausel.

### Offenlegung ohne Zahlen

HyperJar sagte, was es wusste: welche Felder betroffen waren, welche nicht und welche Dienste es wiederherstellte. Überweisungen und Zahlungen mit Chip und PIN laufen wieder; Onlinekäufe waren zum Redaktionsschluss noch ausgesetzt. Aber es sagte nicht, wie viele Kunden, welcher Prozessor, und wie der Angreifer hineinkam. Bei einem Vorfall mit Kinderdaten ist Schweigen zur Zahl kein Verwaltungsdetail.

Das Timing war für den üblichen Standard gut: zwei Tage zwischen der Information des Prozessors an HyperJar und der Information des Unternehmens an die Kunden. Aber die Geschwindigkeit war nicht ganz HyperJars Wahl; sie wurde vom Prozessor bestimmt, der informierte. In diesem Modell weiß ein Kunde, was das letzte Glied der Kette weiß, und das ist ein weiterer Grund, auf den drei unbeantworteten Fragen zu bestehen.

Für Verbraucher drei praktische Schritte: jede Nachricht, die Kartendaten oder einen Code verlangt, als feindlich behandeln, den Kontoauszug über die kommenden Wochen beobachten und die Karte ersetzen, wenn sie bei Onlinehändlern gespeichert ist. Für Unternehmen lautet die Frage, die diese ganze Woche erzwingt: Wer hält die Daten unserer Kunden in unserem Namen, unter welchem Vertrag, und welche Mitteilung erreicht uns, wenn er kompromittiert wird?

Die schwierigere Frage ist strukturell. Ein Zahlungsdienst, der Hunderte Händler bedient, macht einen einzelnen Vorfall zum Ereignis einer Branche. Bis Offenlegungsregeln ein Niveau erreichen, das einem Kunden sagt, wer seine Karte hält, werden die Briefe weiter spät ankommen, und mit so wenigen Zahlen wie möglich.

Mehr auf dieser Website: die Buchungen von Frontier auf dem Server des Angreifers, die Panne bei Pizza Hut Japan und die Panne bei CDS Superstores.
