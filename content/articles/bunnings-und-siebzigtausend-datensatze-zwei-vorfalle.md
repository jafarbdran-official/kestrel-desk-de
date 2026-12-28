---
title: "Bunnings und siebzigtausend Datensätze: zwei Vorfälle, zwei Systeme, eine gemeinsame Ursache"
date: "2026-12-19"
category: "Technik"
slug: "bunnings-und-siebzigtausend-datensatze-zwei-vorfalle"
summary: "Am 18. Dezember veröffentlichte die Einzelhandelskette Bunnings eine Hinweisseite für Kunden und Lieferanten, wonach sie am 9. Dezember einen unbefugten Zugriff auf die Datensätze von rund siebzigtausend Kunden und Lieferanten festgestellt habe, und dass der Zugriff über eine Systemlücke erfolgte, die Konten auf ihren Seiten in Australien und Neuseeland, in ihren Apps Retail und PowerPass und in begrenzten…"
cover: "/assets/covers/bunnings-und-siebzigtausend-datensatze-zwei-vorfalle.webp"
tags: ["Technik"]
---

Am 18. Dezember veröffentlichte die Einzelhandelskette Bunnings eine Hinweisseite für Kunden und Lieferanten, wonach sie am 9. Dezember einen unbefugten Zugriff auf die Datensätze von rund siebzigtausend Kunden und Lieferanten festgestellt habe, und dass der Zugriff über eine Systemlücke erfolgte, die Konten auf ihren Seiten in Australien und Neuseeland, in ihren Apps Retail und PowerPass und in begrenzten Lieferantensystemen betraf, so die neuseeländische Seite Stuff, die am Vortag darüber berichtete.

Der Satz, bei dem man innehalten sollte, ist nicht die Zahl, sondern das, was folgt: das Unternehmen erklärte, seine Untersuchung habe danach „einen weiteren unbefugten Zugriff auf Kundeninformationen auf unseren E-Commerce-Plattformen" festgestellt, also Websites, Apps und Bunnings Marketplace, und die beiden Vorfälle „betreffen verschiedene Systeme, sind aber durch dieselbe Ursache verbunden". Das ist eine präzise Formulierung und sollte langsam gelesen werden, denn sie bedeutet: getroffen wurde nicht eine Anwendung, sondern etwas, das zwei teilen.

Der Unterschied zwischen den beiden Vorfällen ist kein Verwaltungsdetail. Der erste betrifft Kontodaten; der zweite Kundeninformationen auf Plattformen, die Bestellungen abwickeln. Der erste hat eine veröffentlichte Zahl; der zweite keine in der Erklärung. Wer die Geschichte als „siebzigtausend Datensätze" liest, liest die Hälfte des Vorfalls, denn die zweite Hälfte betrifft Menschen, die tatsächlich etwas gekauft haben, und ihre Zahl wurde nicht genannt.

Das Unternehmen erklärte, zugegriffen worden seien Namen, Adressen, E-Mail-Adressen, Telefonnummern und Bestellinformationen, nicht zugegriffen worden seien Passwörter, Geburtsdaten und Kartendaten. Dieser Satz ist technisch wahr und praktisch irreführend, wenn man ihn als Beruhigung liest. Wer Name, Adresse, E-Mail und Telefonnummer hat und weiß, was wann gekauft wurde, hat alles für eine überzeugende Phishing-Nachricht, denn eine überzeugende Nachricht braucht kein Passwort; sie muss aussehen, als käme sie von einem bekannten Geschäft.

Deshalb wirkt der wichtigste Teil der Erklärung administrativ: Bunnings nannte die offiziellen Domains, aus denen ihre Post kommt, und bat Kunden, verdächtige Nachrichten an eine eigene Prüfadresse weiterzuleiten. Diese Maßnahme ist ein stilles Eingeständnis, dass das nächste Risiko nicht Geld von einer Karte ist, sondern die Nachahmung des Händlers. Ein Unternehmen, das weiß, dass seine Daten draußen sind, weiß, dass ihr erster Gebrauch in seinem eigenen Namen erfolgen wird.

Die technische Bedingung, die beide Vorfälle möglich machte, ist der Zugriff auf die Kontoschicht. Die Lücke betraf, wie das Unternehmen sie beschrieb, „Konten" über mehrere Seiten und Apps, nicht eine Seite auf einer Website. Daher kommt der Satz „dieselbe Ursache": das System, das entscheidet, wer hereinkommt und wer was sieht, ist das gemeinsame System, und wenn es getroffen wird, wird jede Schnittstelle getroffen, die davon abhängt, auch wenn der Kunde getrennte Seiten sieht.

Die Entscheidung, die ein Sicherheitsverantwortlicher in einem E-Commerce-Unternehmen braucht, ist nicht, die betroffene Seite zu patchen. Ein Patch erledigt den ersten Vorfall und lässt die zweite Frage offen: Welche gemeinsame Sache erlaubte es einem Fehler, zwei Systeme zu öffnen? Die Antwort ist meist eine von drei: eine zentrale Authentifizierungsschicht, ein Integrationsdienst zwischen Systemen oder ein Dienstkonto mit Vollmacht über beide. Jede braucht eine andere Maßnahme, und keine findet man beim Lesen von Code statt beim Inventarisieren von Verbindungen.

Die zweite Entscheidung betrifft die Eindämmung. Das Unternehmen erklärte, es habe „den Zugriff auf einige Systeme eingeschränkt und Sicherheit über Serviceverfügbarkeit gestellt" und die Überwachung verstärkt und Systemzugriffe überprüft. Dieser Satz ist ein Indikator für die Größe des Nichtgenannten: den Zugriff auf interne Systeme mitten in der Einkaufssaison einzuschränken kostet Betrieb, und ein Unternehmen trägt das nur, wenn es das Risiko für größer hält.

Die dritte Entscheidung betrifft die Benachrichtigung. Das Unternehmen erklärte, es habe Aufsichtsbehörden in Australien und Neuseeland informiert und Betroffene kontaktiert. Das ist der Teil, der einem Kunden mehr bedeutet als die Erklärung: ob eine Nachricht ankam oder nicht. Wer keine Nachricht erhielt, ist nicht zwingend außerhalb des Vorfalls; er kann in der zweiten Hälfte ohne Zahl stecken.

Ein regionaler Kontext macht diesen Vorfall zu einem Teil eines Musters. Laut Stuff hatte Woolworths bestätigt, dass seine Online-Einkaufsdienste erst im neuen Jahr zurückkehren würden, und in Australien eine dringende gerichtliche Anordnung erwirkt, nachdem behauptet worden war, gestohlene Daten von Millionen Kunden seien online veröffentlicht worden, was das Unternehmen als unbestätigt bezeichnete. Die Seite ergänzte, SkyCity und Crown Law behandelten getrennte Vorfälle, und das neuseeländische National Cyber Security Centre habe zwischen Juli und September rund 1.700 Vorfälle gemeldet, etwa 600 mehr als im Vorquartal.

Diese letzte Zahl ist die wichtigste im ganzen Kontext. Ein Unternehmen meldet siebzigtausend, ein anderes wartet auf ein Gericht, und ein nationales Zentrum sagt, gemeldete Vorfälle hätten sich in einem Quartal fast verdoppelt: was in den Nachrichten erscheint, ist Teil einer größeren Bewegung. Wer einem Vorfall folgt, liest einen Fall; wer nationalen Zahlen folgt, liest einen Trend.

Die Gruppe, die glaubt, außerhalb der Zählung zu stehen, ist der Lieferant. Die Erklärung von Bunnings nennt ausdrücklich „begrenzte Lieferantensysteme", was heißt: ein kleines Unternehmen, das an den Händler verkauft, kann unter den Datensätzen sein, ohne es zu wissen, und seine Geschäftsdaten können Teil des Vorfalls sein. Lieferanten werden meist nicht so benachrichtigt wie Kunden, weil die Verbraucherinformation gesetzlich geregelt ist, während die Information an ein Unternehmen vom Vertrag abhängt.

Der Zeitpunkt verdient eine Pause. Die Ankündigung kam neun Tage nach der ersten Feststellung, Mitte Dezember, auf dem Höhepunkt der Einkaufssaison. Der Zeitpunkt ist kein journalistisches Detail: ein Unternehmen, das auf dem Höhepunkt der Saison ankündigt, weiß, dass die Ankündigung selbst Geld kostet, und dass ein Aufschub in den Januar billiger wäre. Jetzt anzukündigen, während der Zugriff auf interne Systeme eingeschränkt wird, ist der Teil, der zu seinen Gunsten vermerkt werden sollte.

Was unbekannt bleibt, muss gesagt werden: wie viele Menschen der zweite Vorfall umfasste, ob Lieferantendaten tatsächlich abgeflossen sind, wer hinter der Lücke steckt und ob es breite automatisierte Ausnutzung oder eine gezielte Attacke war. Fest steht: siebzigtausend Datensätze in einem ersten Vorfall, ein zweiter Vorfall ohne Zahl, eine gemeinsame Ursache, Eindämmungsmaßnahmen auf dem Höhepunkt der Saison und eine Erklärung, die Kunden gibt, was sie wirklich brauchen: zu erkennen, dass eine Nachricht im Namen des Händlers nicht von ihm ist.

Mehr auf dieser Seite: Quest Diagnostics und 2,45 Millionen, die iranische Kampagne gegen Experten und die 22 CISA-Lücken.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
