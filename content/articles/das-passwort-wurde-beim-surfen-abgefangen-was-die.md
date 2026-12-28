---
title: "Das Passwort wurde beim Surfen abgefangen: Was die Mitteilung von Cdiscount tatsächlich sagt"
date: "2026-12-18"
category: "Technik"
slug: "das-passwort-wurde-beim-surfen-abgefangen-was-die"
summary: "Am 15. Dezember schickte das französische E-Commerce-Unternehmen Cdiscount seinen Kunden einen Brief, in dem es mitteilte, seine Website sei von einem Cyberangriff getroffen worden, bei dem personenbezogene Daten gestohlen wurden."
cover: "/assets/covers/das-passwort-wurde-beim-surfen-abgefangen-was-die.webp"
tags: ["Technik"]
---

Am 15. Dezember schickte das französische E-Commerce-Unternehmen Cdiscount seinen Kunden einen Brief, in dem es mitteilte, seine Website sei von einem Cyberangriff getroffen worden, bei dem personenbezogene Daten gestohlen wurden. Der Brief, den franceinfo von Radio France einsehen konnte, sagt, die Cybersicherheitsdienste von Cdiscount hätten festgestellt, dass die Website „Ziel einer externen böswilligen Handlung“ gewesen sei, und dass „die Daten, die Sie beim Surfen auf unserer Website eingegeben haben, von einem Dritten abgefangen worden sein können“.

Die betroffenen Daten laut Brief: Namen, Vornamen, Geburtsdaten, Postanschriften, E-Mail-Adressen und Passwörter. Das Unternehmen sagt, „Ihre Bankdaten sind von diesem Vorfall nicht betroffen“, nennt aber keine Zahl der betroffenen Kunden. Es ergänzt, „alle notwendigen Sicherungsmaßnahmen wurden sofort umgesetzt: Der Vorfall ist behoben und die Website gesichert. Wir haben Ihr Passwort bereits zurückgesetzt.“ Die Daten „könnten für Betrugs- und Phishing-Versuche genutzt werden“, und der Vorfall „wird“ der CNIL, der französischen Datenschutzbehörde, gemeldet.

Die wichtigste Zeile im Brief ist nicht die Datenliste, sondern die Beschreibung des Ereignisses: Daten, die beim Surfen auf der Website eingegeben wurden, können von einem Dritten abgefangen worden sein. Das beschreibt ein Abfangen im Moment der Eingabe, nicht eine Extraktion aus einer Datenbank. Der Unterschied zählt analytisch, auch wenn er für den Kunden gleich aussieht.

Bei einem Datenbankeinbruch erreicht ein Angreifer eine Tabelle mit Namen und gespeicherten Passwörtern, und die Fragen betreffen Speicherung und Hashing. Beim Abfangen bei der Eingabe zeichnet bösartiger Code, der in den Seiten der Website läuft, auf, was ein Nutzer tippt, bevor es an den Server geht. Das heißt Web-Skimming oder Payment-Skimming, es ist auf E-Commerce-Websites verbreitet und kommt meist über ein externes Skript, ein kompromittiertes Plugin oder eine Lücke auf der Kassenseite.

Wenn diese Lesart stimmt, sind die Fragen, die das Unternehmen sich stellen muss, weiter als „wer ist reingekommen?“. Wie viele Tage lief der Code? Welche Seiten genau: nur Login, Kontoerstellung oder Kasse? Und wurden Daten beim Tippen oder beim Absenden erfasst, denn das entscheidet, ob Kartendaten überhaupt durch die Seite liefen. Cdiscount sagt, Bankdaten seien nicht betroffen, was völlig möglich ist, wenn die Zahlung auf der Seite eines externen Anbieters erfolgt, aber es braucht Bestätigung statt Vermutung.

### Warum ein Passwort mehr zählt als Name und Adresse

Name, Adresse und Geburtsdatum haben Wert beim Phishing, ein Passwort hat überall sonst Wert. Menschen verwenden Passwörter mehrfach, und viele nutzen eines für E-Mail, für einen Shop und für die Bank. Wenn das Passwort eines Shops mit einer E-Mail-Adresse abfließt, ist der erste Schritt des Angreifers kein Betrug gegen den Shop, sondern der Versuch desselben Passworts bei E-Mail und Finanzdiensten, ein automatisierter und schneller Vorgang.

Das Passwort zurückzusetzen ist deshalb richtig, aber nicht ausreichend. Die vollständige Reaktion umfasst das Ungültigmachen offener Sitzungen, denn wer vor dem Reset im Konto war, kann noch drin sein, und den Hinweis an den Nutzer, was mit den anderen Konten zu tun ist, in denen dasselbe Passwort gilt. Der Brief sagt nicht, ob Sitzungen ungültig gemacht wurden.

### Die Reset-Mail ist selbst eine Gelegenheit für Phishing

Es gibt ein praktisches Detail, das fast keine Berichterstattung erwähnt: Wenn ein Unternehmen eine Datenpanne ankündigt und Kunden bittet, Passwörter zu ändern, verschicken Kriminelle Mails, die die Nachricht des Unternehmens nachahmen und „das Konto bestätigen“ oder „das Passwort über diesen Link ändern“ verlangen. Weil der Nutzer eine Nachricht des Unternehmens erwartet, klickt er.

Die Regel hier ist eine Zeile: Ändere ein Passwort nie über einen Link in einer Nachricht, nur über die im Browser eingegebene Website oder die offizielle App. Und eine zweite: Wenn eine Nachricht Kartendaten oder einen Code verlangt unter dem Vorwand, „dein Konto nach der Panne zu sichern“, ist sie nicht vom Unternehmen, denn kein legitimes Unternehmen fragt per Mail nach Kartendaten.

Sie nennt keine Kundenzahl, keine Dauer des Codes, keinen Bericht, wie er gefunden wurde, und keine Aussage, ob die Aufsicht innerhalb der gesetzlichen Frist informiert wurde. Die Meldung an die CNIL steht im Futur („wird gemeldet“), was heißt: Der Brief an die Kunden kam vor der formellen Meldung. Das ist nach europäischem Recht erlaubt, wo eine Verzögerung begründet ist, aber es lohnt, dem nachzugehen.

Die fehlende Zahl ist keine Formalität. Sie bestimmt die Größe des Risikos, ob der Vorfall eine Erklärung auf der Website statt nur einer Mail verdient und ob Aufsichten ein Verfahren eröffnen. Ein Unternehmen ohne Zahl lässt den Kunden ohne Information urteilen.

Fünf Schritte in dieser Reihenfolge. Erstens: Ändere das Cdiscount-Passwort über die Website selbst, nicht über einen Link. Zweitens: Ändere dasselbe Passwort überall sonst, besonders bei der E-Mail. Drittens: Schalte die Zwei-Schritt-Verifizierung bei E-Mail und Bankkonto ein. Viertens: Rechne mit Phishing, das deinen Namen und womöglich eine Bestellnummer trägt, und klicke nichts darin an. Fünftens: Prüfe in den kommenden Wochen die Kreditkartenabrechnungen und melde jede Transaktion, die du nicht kennst.

Der Vorfall erinnert daran, dass die Kassenseite keine gewöhnliche Seite ist. Jedes dort geladene externe Skript ist eine Tür, jedes alte Plugin im Shop ist eine Tür, und jeder Zugang zum Content-Management-System kann Code auf die Seite bringen. Händler, die Kunden schützen wollen, brauchen drei Praktiken: die Skripte auf der Kassenseite inventarisieren und regelmäßig prüfen, Seiten auf unerwartete Änderungen überwachen und eine Content-Security-Policy setzen, die Skripte unbekannter Herkunft blockiert. Nichts davon verhindert einen Vorfall, aber es verkürzt ihn von Wochen auf Stunden, und der Unterschied zwischen einer Woche und einer Stunde ist der zwischen ein paar Hundert und ein paar Hunderttausend Passwörtern.

Mehr auf dieser Website: Googles erweiterter Schutz, das Redmi Note 18 und das Galaxy S26 Defence.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
