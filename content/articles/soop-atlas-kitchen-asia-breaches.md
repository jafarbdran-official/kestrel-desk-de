---
title: "Zwei Datenlecks in Asien: SOOP meldet 668 durch SQL-Injection exponierte Mitglieder, Atlas Kitchen warnt Gäste in Singapur"
date: "2026-12-10"
category: "Technik"
slug: "soop-atlas-kitchen-asia-breaches"
summary: "Zwei Plattformen in Asien haben diese Woche Datenlecks bei Nutzern offengelegt: die südkoreanische Live-Streaming-Plattform SOOP und die singapurische Restaurantbetriebsplattform Atlas Kitchen. Beide sind kleiner als die Vorfälle der letzten Wochen, doch sie teilen eine Lehre: Bestell- und Kontodaten reichen schon, um eine überzeugende Betrugsnachricht zu bauen, auch ohne Karten und ohne Passwörter."
cover: "/assets/covers/soop-atlas-kitchen-asia-breaches.webp"
tags: ["Technik"]
---

Zwei Plattformen in Asien haben diese Woche Datenlecks bei Nutzern offengelegt: die südkoreanische Live-Streaming-Plattform SOOP und die singapurische Restaurantbetriebsplattform Atlas Kitchen. Beide sind kleiner als die Vorfälle der letzten Wochen, doch sie teilen eine Lehre: Bestell- und Kontodaten reichen schon, um eine überzeugende Betrugsnachricht zu bauen, auch ohne Karten und ohne Passwörter. Alles Folgende stammt aus den am Ende genannten Quellen, und jeder Vorfall wird so wiedergegeben, wie das Unternehmen ihn selbst dargestellt hat.

### SOOP: eine Lücke in der Partnerfunktion

SOOP, früher AfreecaTV, teilte am Mittwoch, 9. Dezember, mit, ein externer Angreifer sei über eine SQL-Injection-Lücke in der Partnerverwaltung von Soop Store, dem Merchandise-Dienst, in die Datenbank eingedrungen. Laut Chosunbiz waren 668 Mitglieder betroffen. Aju Press schreibt, der Angreifer sei am Sonntag, 6. Dezember, gegen 8 Uhr eingedrungen; Chosunbiz nennt dasselbe Datum. Das Unternehmen sagt, es habe das Leck gegen 15 Uhr desselben Tages entdeckt, die Lücke geschlossen, die im Angriff genutzten IP-Adressen blockiert und die gestohlenen Token widerrufen. Laut Chosunbiz meldete es den Vorfall wenige Minuten nach Mitternacht am 7. Dezember der Korea Internet & Security Agency und schrieb betroffene Nutzer einzeln per E-Mail an.

SQL-Injection ist ein alter, bekannter Angriff, bei dem der Angreifer Datenbankbefehle über ein Eingabefeld einschleust, das seine Eingabe nicht prüft, und die Datenbank sie ausführt, als wären sie legitim.

Nach beiden Zeitungen umfassten die gestohlenen Daten Nutzerkennungen, einige Punkte- und Nutzungsprotokolle, Bestellhistorien des Shops und Zahlungsbeträge sowie Authentifizierungstoken, die das Konto mit externen Diensten verbinden. Das Unternehmen sagt, sie hätten keine Personalausweisnummern, keine Zahlungsdaten wie Karten- und Kontonummern, keine Lieferadressen, keine Kontaktdaten und keine Passwörter enthalten. Chosunbiz ergänzt, auch E-Mail-Adressen seien nicht betroffen gewesen, während Aju Press Kontaktdaten nennt, ohne E-Mail ausdrücklich zu erwähnen.

Am meisten Beachtung verdienen die Verknüpfungstoken. Je nach Typ und Berechtigungen können solche Token den Zugang zu einem anderen Dienst ohne Passwort erlauben. In den beiden Quellen fand ich nichts dazu, um welchen Tokentyp es ging und mit welchen Diensten sie verbunden sind; das Unternehmen sagt, es habe sie widerrufen. Nichts deutet darauf hin, dass jemand sie vor dem Widerruf genutzt hat.

### Atlas Kitchen: Namen, E-Mails und Bestelldetails

Laut CNA teilte Atlas Kitchen, eine Plattform, die auf ihrer Website angibt, hunderte Gastronomiemarken nutzten sie, am 9. Dezember Kunden von mindestens vier Unternehmen in Singapur (Khao, Jett Barbecue, Epikebabs und Dame Museum Cafe) mit, eine unbefugte Partei habe bei einem Angriff auf seine Systeme zwischen dem 27. und 28. November auf ihre Daten zugegriffen und/oder sie kopiert. Kurz vor Mitternacht am 2. Dezember habe es erfahren, dass Gästedaten abgeflossen sein könnten, habe den Zugangsweg geschlossen und die Sicherheit verbessert. Das volle Ausmaß, einschließlich der Zahl betroffener Unternehmen und Kunden, bleibt unklar; CNA hat das Unternehmen kontaktiert.

Die Daten umfassten Namen von Kunden, E-Mail-Adressen, ob sie als Gäste bestellt hatten, und Bestelldetails wie Datum, Uhrzeit, Inhalt, Beträge, Notizen und Rabatte sowie Trinkgelder, Erstattungen und Bezeichnungen der Zahlungsmethode wie die Kartenmarke. Bestellnotizen, etwa zu Ernährungsanforderungen, könnten ebenfalls abgeflossen sein, so das Unternehmen. Seine Nachricht an die Kunden von Khao besagt, sensible Daten wie Adressen, Kartennummern, Bankdaten und Passwörter seien nicht betroffen und künftige Bestellungen ebenfalls nicht. Jett Barbecue erklärte in einer WhatsApp-Nachricht, zugegriffen worden sei auf Namen, Telefonnummern, E-Mails und Bestelldetails, und man habe Anzeige erstattet und die Personal Data Protection Commission informiert. Die beiden Nachrichten unterscheiden sich bei den Telefonnummern: die von Atlas, wie CNA sie wiedergibt, erwähnt sie nicht, die von Jett schon.

### Betrug mit echten Daten

Jett Barbecue sagt, es habe Meldungen über betrügerische WhatsApp-Nachrichten erhalten, die Kunden aufforderten, eine Anzahlung von 200 Euro zu leisten, und mit der Streichung ihrer Bestellungen drohten, verschickt von einer Nummer mit Ursprung in Indien. Die Nachrichten hätten am 27. November erlangte Daten verwendet, weitere könnten folgen, und manche Kunden hätten auch Anmelde-E-Mails und weitere WhatsApp-Nachrichten bekommen. Atlas Kitchen sagt, es habe Meldungen über Betrüger erhalten, die sich mit echten Bestelldetails als Unternehmen ausgaben. Es riet Kunden, jede Zahlungsaufforderung direkt beim Unternehmen über Kontaktdaten von dessen offizieller Website oder die ursprüngliche Bestellbestätigung zu prüfen und keine Links anzuklicken, nicht zu zahlen und keine in einer verdächtigen Nachricht genannten Telefonnummern zu verwenden. Wer bereits gezahlt oder Kartendaten geteilt hat, sollte sofort seine Bank kontaktieren und Anzeige erstatten.

CNA merkt an, der Vorfall falle in eine Reihe von Sicherheitsvorfällen in Singapur in den letzten Wochen, darunter der von der Monetary Authority of Singapore am 3. Dezember beschriebene unbefugte Zugriff auf Kundeninformationen über UOB Kay Hian und Azalea Investment Management sowie rund 140.000 kompromittierte Datensätze von Inhabern von Arbeitserlaubnissen bei Fullerton Health im November.

### Meine Meinung

Dies ist meine persönliche Meinung. In beiden Fällen zählt mehr, was nicht gestohlen wurde, als was gestohlen wurde: keine Karten, keine Passwörter, und trotzdem hat der Betrug in Singapur schon begonnen. Wer Ihren Namen kennt, was Sie bestellt haben und wie viel Sie gezahlt haben, kann Sie als das Restaurant kontaktieren. Bei SOOP interessieren mich die Token, und ich warte auf einen Beleg, dass sie nicht genutzt wurden. Mein allgemeiner Rat an alle, die eine Nachricht zu einer Bestellung erhalten: zahlen Sie nicht über einen Link in einer Nachricht, fragen Sie das Restaurant unter einer Nummer, die Sie kennen, und schließen Sie nicht daraus, dass keine Karten im Leck waren, Sie seien vor Betrug sicher.

Automatische Übersetzung des arabischen Originals; nicht von einem Redakteur geprüft. Die arabische Ausgabe ist die maßgebliche Fassung.
