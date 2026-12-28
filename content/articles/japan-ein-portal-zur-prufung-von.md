---
title: "Japan: Ein Portal zur Prüfung von Altersvorsorge enthielt Kontonummern und 850 PINs, und die kleine Zahl ist das große Risiko"
date: "2026-12-25"
category: "Technik"
slug: "japan-ein-portal-zur-prufung-von"
summary: "Die Sumitomo Mitsui Trust Bank teilte am 21. Dezember mit, ihr Portal Sumitomo Mitsui Trust Life Guide und zugehörige Systeme seien unbefugt angegriffen worden und Kundeninformationen könnten abgeflossen sein, wie ASCII.jp am 22. Dezember und Japanities am selben Tag unter Berufung auf die japanische Mitteilung berichteten."
cover: "/assets/covers/japan-ein-portal-zur-prufung-von.webp"
tags: ["Technik"]
---

Die Sumitomo Mitsui Trust Bank teilte am 21. Dezember mit, ihr Portal Sumitomo Mitsui Trust Life Guide und zugehörige Systeme seien unbefugt angegriffen worden und Kundeninformationen könnten abgeflossen sein, wie ASCII.jp am 22. Dezember und Japanities am selben Tag unter Berufung auf die japanische Mitteilung berichteten. Die betroffenen Daten reichen bis etwa 3,77 Millionen Datensätze: rund 3,6 Millionen zu betrieblichen Rentenplänen mit Beitragszusage und etwa 170.000 Anträge auf Sparpläne.

Die Bank erklärte, sie habe den unbefugten Zugriff am 18. Dezember erkannt und die betroffene Website von externen Netzen getrennt, am 19. Dezember Spuren gefunden, dass ein Dritter Kundendaten eingesehen habe, und sie untersuche, ob Daten abgeflossen sind. Die Rentendaten enthielten Namen, Geburtsdaten und grundlegende Rentennummern, und bei rund 210.000 Leistungsempfängern auch die Leistungsbeträge und die Nummern der Bankkonten, auf die ausgezahlt wird. Die Spartensätze enthielten Namen, Geburtsdaten und Sparbeträge, und in 850 Fällen könne die PIN der Geldkarte abgeflossen sein. Die Bank erklärte, sie habe Schutzmaßnahmen für Konten mit möglicherweise abgeflossener PIN ergriffen, kontaktiere die Inhaber direkt, und bis zur Mitteilung seien keine missbräuchliche Nutzung und kein finanzieller Schaden bestätigt.

Die Nachricht lässt sich als großer Vorfall lesen oder als präziser, und der Unterschied verdient einen Moment. Wer 3,77 Millionen liest, nimmt an, das Risiko sei gleichmäßig verteilt, doch das eigentliche Risiko sammelt sich in drei kleinen Feldern: den Kontonummern der Leistungsempfänger, den grundlegenden Rentennummern und der PIN von 850 Karten. Der große Vorfall steckt nicht in den großen Zahlen, sondern in den Feldern, die Geld öffnen oder Identität belegen.

Die technische Voraussetzung ist nicht komplex: ein Portal, in dem ein Renteninhaber seinen Stand prüft und einen Sparantrag stellt, sodass Identitäts- und Finanzdaten an einem Ort zusammenlaufen, den der Nutzer von außen erreicht. Der strukturelle Fehler ist, dass ein Feld wie die PIN einer Geldkarte überhaupt nicht in der Datenbank eines Anzeigeportals liegen sollte, denn das Portal muss einen Stand zeigen, nicht Bargeld ausgeben. Liegt das Feld dort, wo es nicht gebraucht wird, wird jeder Fehler an dieser Stelle unmittelbar ein Fehler am Geld.

Wer ist tatsächlich exponiert? Der Leistungsempfänger, weil seine Kontonummer und sein Leistungsbetrag dem bekannt sind, der den Datensatz gelesen hat, eine Kombination, die in einer überzeugenden Phishing-Nachricht genutzt wird: hier ist die Bank, es gibt eine Änderung Ihrer Überweisungsdaten. Dann die 850 Karteninhaber, weil die PIN zusammen mit der Kartennummer eine Abhebung erlaubt, bevor jemand einen Hinweis liest. Für die übrigen Millionen geht es um Marketing und Phishing statt um direkte Abhebung, was sie nicht sicher macht, sondern anders gefährdet.

Wer sich für exponiert hält und es nicht ist? Jeder Kunde der Bank, der genau dieses Portal nicht nutzt. Das Portal betrifft Mitglieder betrieblicher Renten und Antragsteller von Sparplänen, und die Bank hat weitere Dienste, die in der Mitteilung nicht genannt sind. Eine Bank, deren Portal angegriffen wurde, mit allen Konten der Bank gleichzusetzen, schadet dem Vertrauen mehr als dem Geld und lenkt von der richtigen Handlung ab.

Der Satz, der die größte Aufmerksamkeit verdient, ist jener, dass kein finanzieller Schaden bestätigt sei. Das ist ein Satz über die Zeit, nicht über Sicherheit: Er bedeutet, dass bis zum 21. Dezember keine Spur aufgetaucht war, nicht dass keine kommen wird. Bei PINs und Kontonummern zeigt sich die Spur meist Wochen später, wenn die Daten für eine Abhebung oder Überweisung genutzt werden, weshalb die richtige Reaktion nicht mit der Mitteilung endet.

Die Entscheidung, die ein Verantwortlicher einer arabischen Finanzinstitution in einem ähnlichen Fall treffen sollte, lässt sich in vier Punkten fassen. Erstens Bewegungsdaten von Anzeigedaten trennen: PIN und vollständige Kontonummern liegen nicht in einem System, aus dem ein Stand angezeigt wird. Zweitens feststellen, was das Portal nicht braucht, und es maskieren oder entfernen, denn jedes zusätzliche Feld ist eine dauerhafte Verpflichtung. Drittens Muster beobachten statt nur Vorfälle: dass ein Dritter in kurzer Zeit große Datenmengen einsehen kann, ist ein Signal, das vor der Beschwerde sichtbar ist. Viertens ein Meldeplan, der trennt, wer heute eine PIN ändern muss, von wem ein Konto beobachten sollte, denn eine einzige allgemeine Mitteilung erzeugt entweder Panik oder Gleichgültigkeit.

Ein Punkt zum Finanzsektor der Region bleibt: Viele Portale, die einen Stand zeigen oder einen Antrag erlauben, speichern mehr Daten als sie anzeigen, weil sie auf einer Datenbank statt auf zwei Systemen gebaut wurden. Der Unterschied ist keine große Zusatzkosten, sondern eine Designentscheidung vor dem Vorfall, nicht danach.

Was wir nicht wissen: ob die Daten tatsächlich abgeflossen sind, wie viele Menschen die PINs nach der Prüfung betreffen, ob sie genutzt wurden und wer eingedrungen ist. Die Bank sagte, sie untersuche, und das ist in dieser Phase die ehrliche Antwort.

### Verwandte Artikel

Marokko: Die Festnahme des Kazu-Betreibers gibt die Daten von 100.000 Patienten nicht zurück, und das ist die Lehre

VAE: Die SMS-Frist endet am 31. Dezember, und der Absender-Fälscher arbeitete über einen Vermittler, nicht über das Netz

Ägypten: 7,76 Millionen Datensätze von sechs staatlichen Universitäten, und die richtige parlamentarische Frage ist nicht, ob das Leck echt ist
