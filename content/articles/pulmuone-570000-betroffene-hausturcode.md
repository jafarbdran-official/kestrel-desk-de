---
title: "Pulmuone meldet 570.000 Betroffene zwei Tage nach Lotte On: ein Hauseingangscode ist kein Datum, sondern ein Geheimnis, das nie gespeichert werden sollte"
date: "2026-12-12"
category: "Technik"
slug: "pulmuone-570000-betroffene-hausturcode"
summary: "Das koreanische Lebensmittelunternehmen Pulmuone hat erklärt, die Daten von rund 570.000 Menschen könnten offengelegt worden sein, darunter 162.000 registrierte Kunden, 14.000 Menschen, die über seinen Geschenkdienst Geschenke erhielten, und 393.000 ruhende Mitglieder. Ein externer Eindringling habe am 9."
cover: "/assets/covers/pulmuone-570000-betroffene-hausturcode.webp"
tags: ["Technik"]
---

Das koreanische Lebensmittelunternehmen Pulmuone hat erklärt, die Daten von rund 570.000 Menschen könnten offengelegt worden sein, darunter 162.000 registrierte Kunden, 14.000 Menschen, die über seinen Geschenkdienst Geschenke erhielten, und 393.000 ruhende Mitglieder. Ein externer Eindringling habe am 9. Dezember gegen 20:32 Uhr sein System erreicht und Kundendaten ohne Berechtigung eingesehen, berichten SBS und die Financial News.

Die veröffentlichte Liste umfasst neun Datenarten: Benutzerkennungen, verschlüsselte Passwörter, Namen, Telefonnummern, E-Mail-Adressen, Geburtsdaten, Geschlecht, Adressen und gemeinsam genutzte Hauseingangscodes. Pulmuone kündigte den Vorfall in einem Hinweis im Namen von Vorstandschef Lee Woo-bong auf der Website von Shop Pulmuone an und verschickte einzelne Textnachrichten; man habe jedes möglicherweise betroffene Feld aufgeführt, weil sich nicht genau bestimmen lasse, was bei welchem Kunden abgeflossen sei.

Es ist der zweite Vorfall dieser Art in drei Tagen. Zwei Tage zuvor meldete Lotte On eine Sicherheitslücke mit 7,14 Millionen betroffenen Mitgliedern, und dasselbe Feld, das gemeinsame Eingangspasswort, stand auf dieser Liste. Dass dasselbe Feld bei zwei großen Unternehmen auftaucht, ist kein Zufall, sondern ein Zeichen einer verbreiteten Praxis im koreanischen Onlinehandel: Der Haustürcode wird abgefragt, um die Lieferung zu erleichtern, damit der Fahrer den Eingang öffnen und die Bestellung an die Wohnungstür bringen kann, statt sie auf der Straße abzulegen.

Die technische Frage, bei der man stehen bleiben sollte: Warum werden Passwörter „verschlüsselt" gespeichert, während der Eingangscode im lesbaren Format liegt? Die Antwort ist, dass das Unternehmen ein Geheimnis schützen kann, das es nie lesen muss, und das Passwort deshalb in einer nicht umkehrbaren Form speichert. Der Eingangscode ist nutzlos, wenn der Fahrer ihn nicht lesen kann, also muss er lesbar gespeichert werden, was jede Sicherung und jede Sicherheitslücke in einen direkten Abfluss eines physischen Geheimnisses verwandelt.

Das ist der Kern: Manche Daten lassen sich nur schützen, indem man sie nicht erhebt. Der Eingangscode lässt sich verschlüsseln, aber Verschlüsselung bedeutet, dass irgendwo ein Schlüssel liegt, und wer an das System und seinen Schlüssel gelangt, liest den Code wie der Fahrer. Er lässt sich hashen, aber Hashing verhindert das Lesen und zerstört damit seine Funktion. Das Feld selbst ist der Mangel, nicht die Art der Speicherung.

Damit wird die Managemententscheidung klar und schwieriger, als sie klingt: Plattformen müssen den Lieferweg so umgestalten, dass er den Eingangscode gar nicht braucht — Lieferung am Tor, ein Anruf bei Ankunft, Paketfächer oder ein einmaliger temporärer Code, den der Kunde für eine bestimmte Sendung ausgibt, statt eines dauerhaften Codes, der zum ganzen Gebäude gehört. Jeder Kompromiss, der das Speichern des dauerhaften Codes in der Datenbank der Plattform akzeptiert, erzeugt dasselbe Problem erneut.

Hier ist wichtig, wer tatsächlich betroffen ist. Erstens der Kontoinhaber: Name, Telefon, Adresse, vielleicht E-Mail. Die zweite, breitere Gruppe sind alle, die im selben Gebäude wohnen, denn ein gemeinsamer Eingangscode gehört nicht der Person, die bestellt hat. Ein Unternehmen, das den Code „zur Erleichterung der Lieferung" erhob, verteilte das Risiko auf Menschen, die sich dort nie angemeldet und nichts zugestimmt haben, und dieser Schaden erscheint nicht in der Zahl der Betroffenen, denen das Unternehmen Nachrichten schickt.

Das Ausmaß zeigt sich in einem kleinen Detail der Mitteilung: Das Unternehmen erklärte, alle möglichen Felder aufgeführt zu haben, weil es nicht bestimmen kann, was bei welchem Kunden abgeflossen ist. Das heißt, es führt Protokolle, die ihm nicht sagen, was tatsächlich gelesen wurde — eine Protokollierungsschwäche, die nicht weniger wichtig ist als die Lücke selbst. Eine Organisation, die weiß, was sie speichert, aber nicht, wer was gelesen hat, kann den Menschen nicht sagen, wogegen sie sich schützen sollen, und übergibt ihnen stattdessen eine vollständige Liste.

Der praktische Schaden endet nicht beim direkten Diebstahl. Wer eine Wohnadresse und den Eingangscode hat, weiß, wie man an die Wohnungstür kommt, und weiß, wann ein Paket unterwegs ist, wenn auch Bestelldaten offenliegen. Mit Name und Telefonnummer des Bewohners lässt sich ein überzeugender Anruf an der Tür oder am Telefon bauen. Das macht diese Daten gefährlicher als eine gestohlene E-Mail-Adresse, auch wenn das erste wie „eine kleine Angabe" und das zweite wie „sensible Daten" aussieht.

Was von der koreanischen Aufsicht nach zwei identischen Vorfällen in drei Tagen zu verlangen ist, sind keine Aufklärungskampagnen und keine Geldbuße für ein Unternehmen, sondern eine klare Regel: Ein gemeinsamer Eingangscode ist kein personenbezogenes Datum, das man mit Einwilligung erhebt, sondern ein physisches Geheimnis einer Gruppe von Bewohnern und sollte nicht in E-Commerce-Systemen gespeichert werden. Solche Regeln gibt es in anderen Bereichen mit physischen Zugangsgeheimnissen längst, und es gibt keinen Grund, den Einkauf auszunehmen.

Für eine betroffene Person sind die ersten Schritte praktisch: den Haustürcode ändern, wenn möglich, sonst die Hausverwaltung informieren, das Passwort des Einkaufskontos und jedes andere Konto mit demselben Passwort ändern, auf Sendungen oder Erstattungsanfragen in ihrem Namen achten und Nachrichten misstrauen, die ihre Bestelldaten nennen und zur Bestätigung auffordern. Vor allem sollte sie wissen, dass das Feld „Eingangscode" im Profil gelöscht und nicht nur aktualisiert gehört.

Automatische Übersetzung des Originals; nicht von einem menschlichen Redakteur gegengelesen. Die arabische Ausgabe ist die maßgebliche Fassung.
