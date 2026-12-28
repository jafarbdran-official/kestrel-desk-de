---
title: "Ein Anruf vom „IT-Support“: Wie ein Eindringling in die Regierung von Nova Scotia kam"
date: "2026-12-18"
category: "Ransomware"
slug: "ein-anruf-vom-it-support-wie-ein-eindringling-in-die"
summary: "Am 17. Dezember veröffentlichte die Regierung der kanadischen Provinz Nova Scotia eine Erklärung: Eine unbefugte Partei habe sich als IT-Supportpersonal ausgegeben und eine Beschäftigte des öffentlichen Sektors dazu gebracht, auf einen Link zu klicken, wodurch sie Zugang zu einem internen Regierungssystem erhielt."
cover: "/assets/covers/ein-anruf-vom-it-support-wie-ein-eindringling-in-die.webp"
tags: ["Technik", "Ransomware"]
---

Am 17. Dezember veröffentlichte die Regierung der kanadischen Provinz Nova Scotia eine Erklärung: Eine unbefugte Partei habe sich als IT-Supportpersonal ausgegeben und eine Beschäftigte des öffentlichen Sektors dazu gebracht, auf einen Link zu klicken, wodurch sie Zugang zu einem internen Regierungssystem erhielt. Die Erklärung nannte dies menschliches Versagen, erklärte, die Cybersicherheitsteams der Regierung hätten reagiert, untersucht und die Intrusion eingedämmt, und die genutzte Methode sei inzwischen geschlossen.

Laut Erklärung wurden nach bisheriger Untersuchung keine personenbezogenen Daten, auch keine Gesundheitsdaten, entnommen, und die zugegriffenen Dokumente seien operative Regierungsdaten. Es heißt aber, Nova Scotia Health und IWK Health arbeiteten mit der Regierung und Cybersicherheitsexperten, um festzustellen, ob Gesundheitsdaten eingesehen oder kopiert wurden, und sollten Betroffene schnellstmöglich informiert werden, falls die Untersuchung eine Kompromittierung personenbezogener Gesundheitsdaten ergibt.

Die wichtigste Zeile betrifft den Angreifer: „Personen, die behaupten, eine Ransomware-Gruppe zu vertreten, haben die Regierung kontaktiert. Die Provinz nimmt ihre Behauptungen ernst, und sie sind Teil der Untersuchung. Die Regierung verhandelt nicht mit Ransomware-Akteuren.“ Die Erklärung nennt die Zusammenarbeit mit dem Canadian Centre for Cyber Security und eine Meldung an die Polizei von Halifax.

Das war kein Zero-Day und kein Fehler in einem Programm. Jemand kontaktierte einen Regierungsangestellten, sagte, er sei vom IT-Support, und überzeugte ihn, auf einen Link zu klicken. Die Technik ist Helpdesk-Imitation und gehört zu den wirksamsten der Welt, weil sie kein Gerät angreift, sondern eine Gewohnheit: den Mitarbeiter, der gelernt hat, mit der IT zu kooperieren, zu öffnen, was sie schickt, und Anweisungen zu folgen.

Weil die Regierung es menschliches Versagen nennt, ist der erste Reflex, dem Mitarbeiter die Schuld zu geben. Schuld ist keine Analyse. Die richtige Frage ist, wie ein Außenstehender einen Mitarbeiter überzeugen konnte, er sei vom IT-Support. Die Antwort liegt meist in drei Verfahrenslücken: kein Standardweg, die Identität eines Anrufers vor einer Anfrage zu prüfen, die Erlaubnis, dass ein externer Link eine interne Login-Seite öffnet, und unzureichende Authentifizierung auf dem erreichten Konto.

Erstens: Identität vor Support prüfen. Jede Organisation, die einen Anruf vom „IT-Support“ erhält, braucht ein bekanntes Verfahren: eine interne Nummer für den Rückruf, eine Ticket-Referenz, eine Authenticator-Abfrage. Das Verfahren muss geschrieben und gelehrt sein, nicht vom Mitarbeiter improvisiert.

Zweitens: Links, die Login-Seiten öffnen. Klickt ein Mitarbeiter einen Link, der eine Login-Seite öffnet, die der eigenen Organisation ähnelt, geht das Passwort hinaus. Die Antwort ist nicht nur „klick keine Links“, sondern phishing-resistente Anmeldung: physische Sicherheitsschlüssel oder FIDO-Standards, die kein Geheimnis senden, das eine gefälschte Seite abfangen kann.

Drittens: Netztrennung. Die Regierung sagt, die erreichten Daten seien operativ, und prüfe nun, ob Gesundheitsdaten berührt wurden. Das heißt, der Zugang von einem Verwaltungssystem zu Gesundheitssystemen ist entweder nicht vollständig getrennt oder noch nicht verstanden. In jeder Regierung sollte es eine Grenze zwischen Verwaltungsnetz und Gesundheitssystemen geben, die nur mit konkreten, protokollierten Berechtigungen überschritten wird.

### Transparenz: Was die Erklärung richtig machte und was zu spät kam

Die Erklärung ist an einem Punkt gut: Sie trennt Bekanntes von Unbekanntem, sagt nicht „kein Risiko“, sondern „nach bisheriger Untersuchung keine personenbezogenen Daten entnommen“, und erklärt, was passiert, wenn sich die Einschätzung ändert. So behandelt man einen Vorfall, der nicht vorbei ist.

Aber sie kam am 17. Dezember, und der Zugang geschah am 30. November. Siebzehn Tage zwischen Intrusion und öffentlicher Erklärung. Ein Teil davon ist für Eindämmung und Untersuchung nötig, ein Teil lässt sich mit einer kurzen ersten Erklärung kürzen: Es gab einen Vorfall, wir arbeiten daran, wir veröffentlichen, was wir wissen. Ein Bürger, der siebzehn Tage später davon liest, darf fragen, was dazwischen geschah.

### „Keine Verhandlungen“: eine richtige Entscheidung, die Erklärung braucht

Dass die Regierung nicht mit Ransomware-Akteuren verhandelt, ist Standardpolitik vieler öffentlicher Stellen und logisch: Zahlen garantiert keine Löschung und ermutigt Angriffe anderswo. Aber die Ankündigung braucht eine begleitende Erklärung, was stattdessen passiert: Gibt es einen Wiederherstellungsplan aus Backups, wie lange dauert die Wiederherstellung, und wurden mögliche Betroffene vorab informiert, damit sie ihre Konten beobachten?

Eine Frage beantwortet die Erklärung nicht: Hat die Gruppe, die die Regierung kontaktierte, irgendeinen Beleg geliefert, dass sie in den Systemen ist? Die Behauptung einer Ransomware-Gruppe ist kein Beweis, und Kontakt heißt nicht, dass gestohlene Daten existieren. Die Regierung behandelt die Behauptung als Teil der Untersuchung, was richtig ist, aber die Öffentlichkeit sollte verstehen: „eine Ransomware-Gruppe sagt“ ist nicht „Daten wurden gestohlen“.

### Was öffentliche Stellen in der Region tun sollten

Die Region durchläuft eine breite Digitalisierung öffentlicher Dienste, und was in Nova Scotia geschah, wiederholt sich Wort für Wort auf Arabisch: Jemand ruft an, sagt, er sei vom technischen Support des Ministeriums, und bittet einen Mitarbeiter, einen Link zu öffnen, um seine Daten zu aktualisieren. Vier Schritte senken das Risiko: ein Standardverfahren zur Prüfung der Identität eines Anrufers, phishing-resistente Zugangsschlüssel für alle Beschäftigten, klare Berechtigungsgrenzen zwischen Verwaltungs- und sensiblen Dienstsystemen und eine fertige erste Erklärung, die binnen 24 Stunden erscheint. Ein Staat, der zwei Wochen wartet, um zu sagen, dass etwas geschah, verliert Vertrauen, das er mit zwei Sätzen hätte behalten können.

Mehr auf dieser Website: Googles erweiterter Schutz, das Redmi Note 18 und das Galaxy S26 Defence.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
