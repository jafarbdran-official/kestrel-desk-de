---
title: "Nestlé untersucht einen möglichen Sicherheitsvorfall, nachdem zwei Erpressergruppen behaupten, Daten gestohlen zu haben"
date: "2026-12-10"
category: "Ransomware"
slug: "nestle-cyberattack-two-groups-claim"
summary: "Der Schweizer Lebensmittel- und Getränkekonzern Nestlé untersucht nach eigenen Angaben «Hinweise auf einen Cybersicherheitsvorfall», nachdem zwei Online-Erpressergruppen behauptet haben, in seine Systeme eingedrungen zu sein und Daten gestohlen zu haben. BleepingComputer und SecurityWeek berichteten am 8."
cover: "/assets/covers/nestle-cyberattack-two-groups-claim.webp"
tags: ["Technik", "Ransomware"]
---

Der Schweizer Lebensmittel- und Getränkekonzern Nestlé untersucht nach eigenen Angaben «Hinweise auf einen Cybersicherheitsvorfall», nachdem zwei Online-Erpressergruppen behauptet haben, in seine Systeme eingedrungen zu sein und Daten gestohlen zu haben. BleepingComputer und SecurityWeek berichteten am 8. Dezember, das Unternehmen habe nicht bestätigt, dass Daten gestohlen wurden, und nicht gesagt, wie es zu dem Vorfall kam. Alles Folgende, das von den beiden Gruppen stammt, ist eine Behauptung, die das Unternehmen nicht bestätigt hat.

### Was das Unternehmen sagte

Ein Sprecher von Nestlé sagte zu BleepingComputer: „Nestlé untersucht derzeit Hinweise auf einen Cybersicherheitsvorfall. Wir haben externe Cybersicherheitsexperten hinzugezogen, die gemeinsam mit unseren Teams Art und Umfang bewerten." Er ergänzte: „Zum jetzigen Zeitpunkt haben wir keine Auswirkungen auf unseren Betrieb festgestellt, der normal weiterläuft." SecurityWeek zitiert das Unternehmen mit den Worten, es werde im Verlauf der Untersuchung geeignete Schritte unternehmen.

### Die erste Gruppe: Emperador

Am Abend des Sonntags, 6. Dezember, setzte eine Gruppe namens Emperador das Unternehmen auf ihre Erpresserseite, veröffentlichte 218,4 KB angeblich gestohlener Daten und forderte ein Lösegeld von 80 Millionen Dollar. Die Gruppe behauptet, 51 GB in rund 360.000 Dateien erbeutet zu haben, darunter Datensätze aus Microsoft Entra ID (früher Azure Active Directory), Ausweisfotos von Mitarbeitern, Zahlungsprotokolle, Finanzinformationen, personenbezogene Kundendaten und SAP-Stellendaten. SecurityWeek ergänzt, die Gruppe wolle Zahlung in Bitcoin oder Monero und setze dem Unternehmen eine Frist bis zum 26. Dezember, bevor sie die Daten veröffentlicht, und spreche von mehr als 138.000 Ausweisfotos sowie Daten zu Sozialleistungen und zum Zahlungssystem NestPay.

### Die zweite Gruppe: The Cabal

Am Montag behauptete auch eine Gruppe namens The Cabal, in Nestlé eingedrungen zu sein, und veröffentlichte ein 62 MB großes komprimiertes Archiv, das nach ihren Angaben 987.400 Datensätze aus dem Entra-ID-Verzeichnis des Unternehmens enthält. Laut BleepingComputer nannte Emperador eine fast identische Zahl von 987.909 Datensätzen.

Die Seite schreibt, sie habe Datenproben beider Gruppen geprüft und bestätigt, dass sie übereinstimmende Entra-ID-Benutzerdatensätze enthalten, mit identischen Kontokennungen, Namen, E-Mail-Adressen, Positionen und Abteilungen, sowohl für interne Mitarbeiterkonten als auch für externe Gastkonten. Der Datensatz von The Cabal enthält zusätzliche Angaben wie Bürostandorte, Telefonnummern, Firmennamen und Kontostatus. Emperador veröffentlichte außerdem interne Protokolle vom 8. Oktober 2026, die aus der Zahlungsabwicklung NestPay zu stammen scheinen; BleepingComputer schreibt jedoch, die geprüften Protokolle enthielten keine personenbezogenen Kundendaten und keine Kartennummern. Beide Gruppen drohten mit weiteren Veröffentlichungen.

SecurityWeek ergänzt, eine französische Website, Cyberattaque, habe eine Probe von Emperador erhalten und das Vorhandensein von Microsoft-Konten für Nestlé-Mitarbeiter und Gäste, personenbezogenen Daten, Kennungen sowie Hinweisen auf Amazon Web Services, interne Dienste und den Zahlungsdienstleister Adyen bestätigt.

### Sind die beiden Gruppen verbunden?

BleepingComputer schreibt, die übereinstimmenden Datensätze und die fast gleichen Zahlen legten eine gemeinsame Quelle nahe, doch sei unklar, ob die Gruppen verbunden sind, die Daten von einem gemeinsamen Dritten haben oder Nestlé unabhängig voneinander angegriffen haben. SecurityWeek erwägt, dass sie sich einen Initial-Access-Broker teilen, überlappende Affiliates haben oder eine die Daten der anderen erneut veröffentlicht. Das sind Einschätzungen der Medien, keine bestätigten Fakten.

Laut BleepingComputer ist The Cabal eine relativ neue Erpressergruppe, die sich auf Datendiebstahl spezialisiert hat und in der vergangenen Woche einen KI-gestützten Angriff auf DoorDash für sich reklamierte und eine Probe von 6,9 Millionen Verbraucherdatensätzen veröffentlichte. Have I Been Pwned analysierte später einen größeren Datensatz, der bei diesem Angriff gestohlen worden sein soll, und fand rund 274 Millionen eindeutige E-Mail-Adressen.

### Worauf man achten sollte

Das sind meine allgemeinen Empfehlungen. Verzeichnisdatensätze mit Namen, E-Mails, Positionen und Abteilungen eignen sich für gezieltes Phishing gegen Mitarbeiter und Zulieferer des Unternehmens, daher dürften gefälschte Nachrichten im Namen der Personalabteilung oder des IT-Supports zunehmen. Gäste und Partner mit Gastkonten bei Nestlé sollten bei jeder Nachricht, die ein Passwort oder einen Anmeldecode verlangt, misstrauisch sein und Systeme nur über offizielle Links öffnen.

### Meine Meinung

Dies ist meine persönliche Meinung. Auffällig ist nicht die Zahl, sondern die Übereinstimmung zweier verschiedener Gruppen bei denselben Verzeichnisdatensätzen, was nahelegt, dass die Daten vor der Veröffentlichung durch mehr als eine Hand gehen. Die Forderung von 80 Millionen Dollar ist eine Eröffnungszahl und sagt nichts über den tatsächlichen Schaden. Nestlé hat nicht bestätigt, dass etwas gestohlen wurde, und was die Gruppen veröffentlicht haben, kann vollständig ein Benutzerverzeichnis sein und keine Produktions- oder Zahlungssysteme. Ich warte darauf, dass das Unternehmen sagt, woher die Daten stammen, bevor ich die Größe des Vorfalls beurteile.

Automatische Übersetzung des arabischen Originals; nicht von einem Redakteur geprüft. Die arabische Ausgabe ist die maßgebliche Fassung.
