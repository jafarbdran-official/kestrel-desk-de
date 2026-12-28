---
title: "Japans Arara-Message-Panne: Endgültige Bilanz erreicht 82 Millionen E-Mail-Adressen bei 369 Unternehmen, ausgehend von einer SQL-Injection-Schwachstelle"
date: "2026-12-06"
category: "Technik"
slug: "japans-arara-message-panne-endgultige"
summary: "Japans Paycloud Holdings gab in einer am 4. Dezember eingereichten Offenlegung die Ergebnisse einer externen Untersuchung der Panne bei Arara Message bekannt, einem Massen-E-Mail-Dienst seiner Tochtergesellschaft Arara."
cover: "/assets/covers/japans-arara-message-panne-endgultige.webp"
tags: ["Technik"]
---

### Paycloud stellt fest: 82 Millionen E-Mail-Adressen wurden bei der Arara-Message-Panne entwendet

Japans Paycloud Holdings gab in einer am 4. Dezember eingereichten Offenlegung die Ergebnisse einer externen Untersuchung der Panne bei Arara Message bekannt, einem Massen-E-Mail-Dienst seiner Tochtergesellschaft Arara. Es sagte, die endgültige Bilanz der entwendeten Daten liege bei 82.035.384 E-Mail-Adressen von 369 Kundenunternehmen, und dass der Ausgangspunkt eine SQL-Injection-Schwachstelle war (bösartige Befehle, die in ein Feld eingegeben werden, das eine Datenbank liest und dann ausführt).

### Wie die Panne geschah

Nach Angaben des Unternehmens nutzte ein Dritter eine SQL-Injection-Schwachstelle in den Servern des Dienstes aus und erlangte die Verbindungsdaten jedes Servers, dann nutzte er sie, um in die Umgebungen der Kundenunternehmen einzudringen und Datenbankinhalte abzuziehen. Japans Cybersecurity.com gab unter Berufung auf die Offenlegung einen Zeitablauf: Als Aufklärung verdächtige Zugriffe wurden am 27. Oktober entdeckt; verdächtige Nachrichten, die über die Versandplattform gesendet wurden, und Datenextraktion wurden am 28. Oktober bestätigt, dem Tag, an dem die gemeinsame Umgebung abgeschaltet wurde. Daten wurden zwischen dem 29. und 30. Oktober aus Kundenumgebungen abgezogen, und der Dienst wurde am 31. Oktober vollständig ausgesetzt, so die Seite, während die Offenlegung des Unternehmens sagt, die Aussetzung habe am 28. Oktober begonnen.

### Wie viele Daten

Nach Angaben der Seite umfassten die entwendeten Adressen 47.044.397 Adressen mit Zusatzdaten und 34.990.987 Adressen ohne weitere Daten. Die Datenfelder variieren je nach Unternehmen und umfassen Namen, Geschlechter, Geburtsdaten, Telefonnummern, Mitgliedsnummern und Adressen, und das Unternehmen sagte, auch Datensätze wie Versandempfänger seien betroffen. Die Seite erklärte, dass die Zahl Adressen zählt, nicht Menschen, und dass Kreditkartennummern nicht enthalten sind, weil das Unternehmen sie nicht speichert. Die Zahl stieg von den 81.329.467 aus dem Bericht vom 6. November auf heute 82.035.384, ein Plus von etwa 710.000. Nikkei sagte, das Unternehmen habe mit Stand 6. Dezember erklärt, die Zahl sei endgültig.

### Nach der Panne

Das Unternehmen sagte, es werde die betroffenen Server außer Betrieb nehmen und nicht wiederverwenden, alle Server von Grund auf neu aufbauen und Verwaltungssysteme von Kundenumgebungen trennen. Neue Konten werden für die Verwaltungskonsole und die APIs ausgestellt, die Identitätsprüfung bei der Anmeldung wird verstärkt, Empfängerlisten werden nur zum Versandzeitpunkt vorgehalten und danach gelöscht, und die Aufbewahrungsfrist für Protokolle von Versandfehlern wird verkürzt. Es plant, den Dienst ab dem 8. Dezember schrittweise in einer neuen Umgebung wieder zu starten. Nach Angaben der Seite wurden zwischen dem 28. und 30. Oktober bis zu etwa 7,13 Millionen verdächtige Nachrichten versendet, die sich als Kreditkartenunternehmen ausgaben, und soweit feststellbar wurde kein weiterer Folgeschaden gemeldet.

Meine Meinung: Der Vorfall erinnert daran, dass Massen-E-Mail-Dienste Daten von Dutzenden Unternehmen an einem Ort sammeln, sodass jede Schwachstelle in ihren Servern zu einem weiten Leck wird. Wenn du Kunde eines japanischen Unternehmens bist, das diesen Dienst nutzte, behandle jede Nachricht, die sich als Finanzinstitut ausgibt, als verdächtig, bis du sie über die offizielle Website geprüft hast.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
