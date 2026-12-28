---
title: "Vier der fünf größten Banken Koreas: kleine Zahlen und eine Geschichte, die nicht klein ist"
date: "2026-12-17"
category: "Unternehmenssicherheit"
slug: "vier-der-funf-gro-ten-banken-koreas-kleine-zahlen-und"
summary: "Woori Bank und Standard Chartered Bank Korea meldeten am Donnerstag getrennte Datenpannen. Bei Woori wurde ein externes System kompromittiert, das Anträge für die verbundenen Dienste der Bank abwickelt, wobei 14.175 Datensätze offengelegt wurden: 13.437 von Bankmitarbeitern und 738 von Personen, die diese Dienste beantragt hatten."
cover: "/assets/covers/vier-der-funf-gro-ten-banken-koreas-kleine-zahlen-und.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Woori Bank und Standard Chartered Bank Korea meldeten am Donnerstag getrennte Datenpannen. Bei Woori wurde ein externes System kompromittiert, das Anträge für die verbundenen Dienste der Bank abwickelt, wobei 14.175 Datensätze offengelegt wurden: 13.437 von Bankmitarbeitern und 738 von Personen, die diese Dienste beantragt hatten. Die Felder waren Namen, Benutzerkennungen, Telefonnummern und E-Mail-Adressen, ohne Registriernummern und ohne Finanzdaten, so die Bank.

Bei SC Bank Korea erkannte die Bank am Sonntagabend ungewöhnliche Zugriffsversuche auf einen Zusatzdienst des Online-Bankings. Daten von 236 Kunden wurden offengelegt, darunter Online-Banking-Benutzernummern und Kontonummern. Die Bank setzte den Dienst aus und begann eine vollständige Prüfung.

### Die kleine Zahl ist der Punkt

Für sich gelesen wirken beide gering: 14.000 und 236, gegen 25.000 bei Shinhan im Oktober oder die Millionen anderer Vorfälle. Der koreanische Kontext sagt etwas anderes. Die Finanzaufsicht berichtete, 37 Finanzinstitute hätten zwischen dem 30. September und dem 3. November 40 Sicherheitsvorfälle registriert, mit rund 473.000 bestätigt offengelegten Datensätzen. Vier der fünf größten Banken des Landes haben inzwischen einen Vorfall eingeräumt. Die fünfte, NH NongHyup, ist die einzige Ausnahme.

Die Welle begann vor zwei Monaten. Im Oktober meldete Shinhan rund 25.000 Kunden in einem mutmaßlich KI-gestützten Vorfall, während weitere Pannen 2.210 Kunden bei KB Kookmin und 89 bei Hana trafen. Zugleich versuchten Angreifer es bei Woori, wo ein Intrusion-Prevention-System sie blockierte. Berichte nennen auch die Korea Development Bank, BNK Busan Bank, Versicherer, Wertpapierfirmen und Kartenunternehmen. Das Bild ist nicht ein großer Vorfall, sondern eine Reihe kleiner in Folge.

### Seitensysteme, nicht der Kern

Die wichtige technische Beobachtung ist, dass beide Angriffe periphere Systeme trafen: die Antragsplattform für verbundene Dienste und einen Zusatz im Online-Banking. Nichts im Herzen des Bankensystems. Das ist kein Trost; es ist eine genaue Beschreibung eines Musters. Kernsysteme liegen in regulatorischen Kontrollen, Penetrationstests und ständiger Überwachung. Seitensysteme werden für einen Verwaltungszweck gebaut, manchmal von einem kleinen Team oder einem Dienstleister betrieben, und tragen dennoch Rechte über Datenbanken voller Namen und Telefonnummern.

Woori sagte, die im Angriff genutzten IP-Adressen führten nach Südamerika und Europa, und es werde KI vermutet. Der zweite Teil verdient Sorgfalt: Die Bank liefert keine Belege, und die koreanische Presse berichtet ihre Darstellung. Auch ohne KI ist das, was geschieht, besser als Automatisierung zu beschreiben: breites Scannen exponierter Systeme, Wiederverwendung gestohlener Zugangsdaten, schnelle Ausnutzung veröffentlichter Lücken und koreanischsprachiges Phishing mit weniger Fehlern.

Zuschreibung ist bei dieser Art von Vorfall schwer. Die Adressen führen nach Südamerika und Europa, was Hosting-Infrastruktur oder ein Relaisnetz bedeuten kann statt den Standort des Angreifers. Geteilte Werkzeuge mehrerer Gruppen und als Fertigplattform verkaufte Software machen den technischen Fingerabdruck weniger aussagekräftig, als ein Leser erwarten würde. „KI-unterstützt“ bleibt daher eine Beschreibung der Methode, kein Identitätsnachweis.

### Warum Kontonummern zählen

Die SC-Felder wirken dünn: eine Benutzernummer und eine Kontonummer. In Südkorea ist diese Kombination der Rohstoff für Telefonbetrug. Ein Anrufer kennt deinen Namen und deine Kontonummer, fragt nach einer „verdächtigen Transaktion“ und drängt dich, eine App zu installieren oder Geld auf ein „sicheres Konto“ zu bewegen. Der Vorfall endet nicht mit einem Datenbankabzug. Er endet mit dem ersten Anruf eine Woche später.

Woori sagt, keine Bankkunden seien betroffen. Das stimmt im engen Sinn, aber 13.437 Mitarbeiter sind keine Verwaltungszahl. Es sind Menschen mit Namen und Kontaktdaten, und sie können gerade deshalb das leichtere Ziel sein, weil man sie in der Branche kennt.

Wer profitiert von Mitarbeiterdaten? Jemand, der intern klingen will. Name, Telefonnummer und E-Mail eines Mitarbeiters genügen für einen Anruf, der einen Kollegen überzeugt, dass „die IT“ einen Code oder ein Passwort braucht, oder für eine Nachricht mit echter Signatur an eine andere Person in der Bank. Die 738 Antragsteller sind die schwächere Gruppe: Menschen, die ihre Daten einem kleinen Portal gaben und meist nicht wissen, welches System sie hält oder bei wem sie sich beschweren können.

Es gibt auch ein Anreizproblem bei der Meldung von Pannen. Ein Institut, das einen kleinen Vorfall ankündigt, steht sofort vor Fragen, warum es dazu kam. Eines, das schweigt, steht vor keinen. Wenn 37 Institute in fünf Wochen 40 Vorfälle melden, wird die Summe zur eigentlichen Geschichte, und kein einzelnes Institut erzeugt diese Zahl. Deshalb lohnt es, der Zählung der Aufsicht zu folgen und nicht den verstreuten Pressemitteilungen.

### Was sich ändern muss

Die operative Lehre ist klar und teuer: jedes internetseitige System inventarisieren, auch kleine Zusatzdienste, jedem einen Verantwortlichen zuweisen, Zwei-Faktor-Authentifizierung überall verlangen und die Daten überwachen, die hinausgehen, nicht nur den Verkehr, der hereinkommt. Systeme, die einmal für einen Verwaltungszweck gebaut wurden, fallen aus dem Inventar, und eines davon war hier der Einstieg.

Die Offenlegung bleibt die offene Frage. Eine Zahl von 473.000 Datensätzen bei 37 Instituten in fünf Wochen bedeutet, dass ein koreanischer Kunde verstreute Mitteilungen erhielt statt eines Gesamtbildes. Aggregierte Branchenoffenlegung, die die Aufsicht im Nachhinein erstellte, ist das, was einem Kunden erlaubt, das Ausmaß der Exposition zu verstehen, statt jede Woche eine kleine Geschichte zu lesen.

Was ein Kunde jetzt tun kann, ist begrenzt, aber nicht nichts: niemals einen Code oder ein Passwort in einem Anruf weitergeben, die Bank unter der auf der Karte gedruckten Nummer anrufen statt unter der auf dem Bildschirm, und annehmen, dass Name und Kontonummer in den kommenden Wochen in einem überzeugenden Anruf genutzt werden können.

Mehr auf dieser Website: Kinderdaten auf Prepaidkarten, die Buchungen von Frontier auf dem Server des Angreifers und die Panne bei Goldwin.
