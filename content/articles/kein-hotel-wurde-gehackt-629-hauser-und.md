---
title: "Kein Hotel wurde gehackt: 629 Häuser und 210 Unternehmen in einer einzigen Lücke bei einem Formularanbieter"
date: "2026-12-25"
category: "Technik"
slug: "kein-hotel-wurde-gehackt-629-hauser-und"
summary: "Das japanische Unternehmen Activalues, das die Buchungs- und Anfrageformulare der Hotels betreibt, teilte am 8. Dezember mit und aktualisierte seine Mitteilung am 23. Dezember, am 5. Dezember sei ein unbefugter Zugriff auf eine Funktion bestätigt worden, die Antragsergebnisse im Dienst talkappi anzeigt, und die Wirkung reiche auf 210 Unternehmen und 629 Häuser, wie lainyzine am 25."
cover: "/assets/covers/kein-hotel-wurde-gehackt-629-hauser-und.webp"
tags: ["Technik"]
---

Das japanische Unternehmen Activalues, das die Buchungs- und Anfrageformulare der Hotels betreibt, teilte am 8. Dezember mit und aktualisierte seine Mitteilung am 23. Dezember, am 5. Dezember sei ein unbefugter Zugriff auf eine Funktion bestätigt worden, die Antragsergebnisse im Dienst talkappi anzeigt, und die Wirkung reiche auf 210 Unternehmen und 629 Häuser, wie lainyzine am 25. Dezember und die offizielle Mitteilung von Toyoko Inn vom 17. Dezember berichteten. Das Unternehmen erklärte, weder ein Eindringen in den Server noch ein Zugriff auf das Verwaltungsfenster oder andere Dienste sei bestätigt, und die Lücke, die das Anzeigen der Antragsdaten erlaubte, sei behoben.

Die möglicherweise exponierten Daten sind das, was ein Gast in das Formular schreibt: Name, Telefonnummer, E-Mail-Adresse, Anschrift und die übrigen Antworten, und einige Häuser ergänzten sensible Felder, so nannte JR West Hotels eine Mitglieds-ID und die ID einer auf diese Mitgliedschaft registrierten Verkehrskarte, und Kyoritsu Maintenance nannte Informationen zu Lebensmittelallergien. Einige Häuser veröffentlichten Teilzahlen: 16.766 Fälle bei Kyoritsu, 1.303 im Tokyo Dome Hotel, 489 bei drei Miyako-Hotels und bis zu 67.916 bei Orix in 15 Häusern, während andere keine Zahl nannten. Activalues erklärte, bis zum 23. Dezember nicht bestätigt zu haben, dass ein Dritter die Informationen erlangt oder gespeichert habe, einen Leak aber nicht ausschließen zu können, am 7. Dezember eine Vorabmeldung bei der Kommission für den Schutz personenbezogener Informationen eingereicht zu haben, die betroffenen Links deaktiviert, die Datentrennung verstärkt und eine automatische Sperre ergänzt zu haben.

Der Gedanke, bei dem es sich lohnt innezuhalten: Der Gast hat diesen Anbieter nicht gewählt und kennt seinen Namen nicht, wurde aber seinetwegen exponiert. Die Frage, die jeder Gast sich stellt, ist die falsche: War ich in einem Hotel, das gehackt wurde? Die richtige Frage: Habe ich ein Formular genutzt, das ein Anbieter für hunderte Hotels betreibt? Der Unterschied ist der zwischen einem Vorfall und einer Lieferkette.

Die technische Voraussetzung ist konkret und präzise: Die Lücke lag nicht im Server und nicht im Netz, sondern in einer Funktion, die Antragsergebnisse anzeigt, also in der Berechtigungslogik innerhalb der Anwendung. Der häufige Fehler, der solche Vorfälle erzeugt, ist eine Anwendung, die einen Datensatz anhand einer vom Nutzer übergebenen Kennung anzeigt, statt zuerst zu prüfen, ob der Datensatz ihm gehört. Der Angreifer braucht kein Passwort und keine Schadsoftware, nur eine Zahl in der Anfrage zu ändern und den Datensatz eines anderen zu sehen.

Wer ist tatsächlich exponiert? Der Gast, der eines der Formulare im genannten Zeitraum nutzte, und am wichtigsten ist nicht sein Name, sondern der Inhalt seiner Antworten: eine Lebensmittelallergie, ein besonderer Bedarf, eine auf eine Mitgliedschaft registrierte Verkehrskartennummer oder eine Anschrift. Das sind keine Marketingdaten, sondern Angaben, die in einer überzeugenden Nachricht genutzt werden: hier ist das Hotel, wir müssen Ihre Buchung bestätigen. Wer sich für exponiert hält und es nicht ist? Wer direkt bei einem Hotel buchte, das diesen Anbieter nicht nutzt, oder bei Ankunft bar zahlte und nie ein Online-Formular ausfüllte: Der Vorfall steckt in den Formularen, nicht im ganzen Buchungssystem.

Ein Detail in den Mitteilungen verdient Beachtung: Die Zeiträume unterscheiden sich zwischen den Häusern, einige beginnen im April 2026, andere im Juli 2023. Das heißt, die im Formular angesammelten Daten wurden nach Zweckerfüllung nicht bereinigt und blieben jahrelang anzeigbar. Die Lehre geht über den Vorfall hinaus: Ein Formular mit Freitextantworten wird zum Archiv, wenn es nicht gelöscht wird, und ein Archiv wächst und wird mit dem Alter gefährlicher.

Die Entscheidung, die ein Verantwortlicher einer Hotelgruppe oder eines Betreiberunternehmens treffen sollte, lässt sich in vier Punkten fassen. Erstens die Anbieter erfassen, über die Gästedaten laufen: Die Frage ist nicht, mit wie vielen Anbietern wir zu tun haben, sondern welcher Anbieter die Gästedaten tatsächlich sieht. Zweitens Felder in jedem Formular reduzieren, denn jedes Freitextfeld ist ein Ort, an dem der Gast einträgt, was du nicht wolltest: eine Allergie, eine Kartennummer, eine Anschrift. Drittens die Berechtigung auf Datensatzebene prüfen statt auf Seitenebene, also bestätigen, dass ein Nutzer den Datensatz eines anderen nicht durch Ändern einer Kennung sieht. Viertens Antworten nach Zweckerfüllung löschen, denn Daten, die du nicht behältst, können nicht abfließen.

Für den Gast gibt es eine einfache Entscheidung: Trage in ein Hotelformular nicht ein, was dein Aufenthalt nicht braucht, lege keine Kartennummer und kein Foto eines Dokuments in ein Bemerkungsfeld, und behandle es als exponiert in dem Moment, in dem du es absendest. Eine Nachricht, die dich nach diesem Vorfall um Bestätigung deiner Daten bittet, beantwortet man mit einem Anruf beim Hotel unter der Nummer seiner offiziellen Website, nicht mit einer Antwort.

Ein Punkt zur Offenlegung bleibt: Das Unternehmen erklärte, nicht bestätigt zu haben, dass ein Dritter die Daten erlangt hat, was wahr und zugleich begrenzt ist, denn fehlender Beweis der Entnahme ist kein Beweis der Nichtentnahme, und ein so angekündigter Vorfall lässt den Gast warten. Wer so ankündigt, handelt rechtlich richtig, doch Ehrlichkeit verlangt, dem Gast zu sagen, was er jetzt tun soll, nicht nur, was nicht bestätigt ist.

Was wir nicht wissen: ob jemand die Daten tatsächlich gelesen hat, wie viele Gäste insgesamt betroffen waren, ob die übrigen Hotels ihre Zahlen veröffentlichen und wer eingedrungen ist und warum. Am wichtigsten: ob die Lücke lange vor dem 5. Dezember bestand, denn die genannten Zeiträume deuten auf alte Daten, die anzeigbar waren.

### Verwandte Artikel

KFC Japan: 17,45 Millionen Konten im Prüfumfang, und Kartennummern von Prepaidkarten gingen mit ihren PINs hinaus

Die Upload-Funktion war die Tür: die Montbell-Panne und vier Tage zwischen Diebstahl und Entdeckung

Polizeiberichte im Darknet: wenn das Gestohlene eine Zeugenaussage ist und keine Nummer
