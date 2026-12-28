---
title: "Saudi-Arabien verlangt jetzt quantenresistente Verschlüsselung: was das Streichen von P-256 bedeutet"
date: "2026-12-18"
category: "Technik"
slug: "saudi-arabien-verlangt-jetzt-quantenresistente"
summary: "Am 13. Dezember veröffentlichte die nationale Cybersicherheitsbehörde Saudi-Arabiens eine aktualisierte Fassung ihrer National Cryptographic Standards, ein 52-seitiges Dokument, das die Ausgabe von 2020 ersetzt und die Mindestanforderungen an Verschlüsselung festlegt, die nationale Stellen für zivile und kommerzielle Zwecke erfüllen müssen."
cover: "/assets/covers/saudi-arabien-verlangt-jetzt-quantenresistente.webp"
tags: ["Technik"]
---

Am 13. Dezember veröffentlichte die nationale Cybersicherheitsbehörde Saudi-Arabiens eine aktualisierte Fassung ihrer National Cryptographic Standards, ein 52-seitiges Dokument, das die Ausgabe von 2020 ersetzt und die Mindestanforderungen an Verschlüsselung festlegt, die nationale Stellen für zivile und kommerzielle Zwecke erfüllen müssen. Das Dokument ist kein Hinweis auf eine Schwachstelle und kein Bericht über einen Vorfall. Es ändert die Regel selbst: quantenresistente Verschlüsselung ist jetzt Pflicht, keine künftige Option.

Am selben Tag kündigte Ägypten seine erste nationale Quantentechnologie-Strategie für 2027–2030 an: mindestens 30 Prozent der ausgewiesenen Regierungs- und Kritische-Infrastruktur-Systeme sollen bis Ende 2030 mit quantenresistenter Verschlüsselung laufen, mit einem breiteren Übergang bis 2035. Zusammen zeigen die beiden Schritte, dass die Region Quantencomputing als Regulierungs- und Beschaffungsthema behandelt und nicht als Konferenzthema.

Vier Änderungen verdienen Erklärung, denn jede erzeugt Ingenieursarbeit statt eines Software-Updates.

Erstens ist quantenresistente Verschlüsselung verpflichtend. Jede Verschlüsselung muss gegen Quantencomputer sicher sein, über einen von drei Wegen: Post-Quanten-Algorithmen, vorab geteilte Schlüssel oder Quantenschlüsselverteilung. Entscheidend: Neue Algorithmen müssen mit zugelassenen klassischen in einem hybriden Design kombiniert werden; sie dürfen sie nicht einfach ersetzen.

Zweitens werden weit verbreitete Kurven gestrichen. Die Standards löschen 256-Bit-Kurven, darunter P-256 und Curve25519, heute unter den meistgenutzten im Internet und in Anwendungen, und der Mindeststandard wird 384-Bit-Kurven.

Drittens überleben Altalgorithmen nur zur Kompatibilität. Einige ältere Algorithmen bleiben für bestehende Systeme, das Dokument sagt, sie würden in kommenden Versionen entfernt, und das fortgeschrittene Niveau akzeptiert sie nicht.

Viertens bekommt die Quantenschlüsselverteilung erstmals Anforderungen: Einhaltung anerkannter internationaler Standards, hybrider Betrieb mit Post-Quanten-Algorithmen, ein unabhängiger Validierungsmechanismus und kontinuierliche Überwachung zur Erkennung von Störungen auf dem Kanal. Alle digitalen Zertifikate müssen mit quantenresistenten Algorithmen signiert werden, mit maximal zwei Jahren Gültigkeit für Endzertifikate auf Basisniveau und einem Jahr auf fortgeschrittenem Niveau.

Dringend statt akademisch ist das wegen dessen, was die Branche „jetzt ernten, später entschlüsseln“ nennt. Ein Angreifer, der heute verschlüsselten Verkehr abfangen kann, muss ihn heute nicht brechen; er kann ihn lagern, bis Quantencomputer es können. Daten, die jahrelang gehalten werden, sind exponiert: Gesundheitsakten, Identitätsdateien, Staatsgeheimnisse, Infrastrukturprotokolle, Verträge, die ein Jahrzehnt vertraulich bleiben. Ist das Leben des Geheimnisses länger als das des Schutzes, ist Verzögern keine Option.

Zur Klarheit: Quantencomputer, die heutige Verschlüsselung in Größenordnung brechen, gibt es noch nicht. Aber die Standards für die neuen Algorithmen wurden 2024 veröffentlicht, und Migration dauert Jahre, weil Verschlüsselung kein Programm ist. Sie ist eine Schicht in allem: Website-Verbindungen, private Netze, Zertifikate, Signaturgeräte, Identitätskarten, IoT-Geräte und Code-Signierung.

### Was das Streichen von P-256 und 25519 praktisch bedeutet

Diese zwei Kurven sind das Rückgrat sicherer Kommunikation heute. Wenn ein nationaler Standard sie streicht, ist nicht eine Website betroffen, sondern alles, was von ihnen abhängt: virtuelle private Netze, Dienst-zu-Dienst-Authentifizierung, Geräteidentität, interne Zertifikate, Anwendungen, die ihre Server aufrufen. Der Wechsel zu 384-Bit-Kurven bedeutet größere Zertifikate, mehr Rechenlast und womöglich Leistungsprobleme auf kleinen Geräten und bei Paketgrößen.

Deshalb wählten die Standards das hybride Design statt direkter Ersetzung: klassischen und Post-Quanten-Algorithmus zusammen laufen lassen, damit das System nicht zusammenbricht, wenn einer fällt. Der Preis ist Ingenieursarbeit: größere Schlüssel, längere Zertifikate, mehr Rechenzeit und Kompatibilitätstests gegen alte Systeme. Der Nutzen: Migration wird schrittweise und korrigierbar statt ein einziger Tag, an dem Dienste brechen.

### Kürzere Zertifikatslaufzeiten erzwingen Automatisierung

Die Gültigkeit von Endzertifikaten auf zwei Jahre im Basisniveau und ein Jahr im fortgeschrittenen zu kürzen ist keine kleine technische Zeile. Von Hand verwaltete Zertifikate laufen immer im schlechtesten Moment ab, und viele große Vorfälle der letzten Jahre entstanden durch ein abgelaufenes Zertifikat und nicht durch eine Intrusion. Kürzere Laufzeiten zwingen jede Organisation, Ausstellung, Erneuerung und Überwachung zu automatisieren. Wer das nicht tut, zahlt mit Ausfällen.

### Zwei verschiedene Instrumente: saudische Regulierung, ägyptische Strategie

Saudi-Arabien nutzte bindende Regulierung: Standards, die nationale Stellen befolgen müssen, mit zwei Niveaus, einem Basisniveau entsprechend 128 Bit und einem fortgeschrittenen entsprechend 256, wobei jede Stelle nach Sensibilität ihrer Daten wählt. Ägypten nutzte Strategie und Beschaffung: zeitgebundene Ziele, eine nationale Quantenrisiko-Bewertung im ersten Jahr, eine Roadmap und eine Datei zugelassener Algorithmen sowie ein Verschlüsselungsinventar in mindestens 80 Prozent der Regierungsstellen und strategischen Institutionen bis Ende des dritten Jahres. Vor allem enthält die ägyptische Seite eine Beschaffungsbedingung: Künftige staatliche ICT-Käufe verlangen Krypto-Agilität, die Fähigkeit, Verschlüsselung ohne Neuaufbau des Systems zu ändern, zugelassene Übergangspfade und sichere Updates, von Anfang an eingeplant für 75 Prozent der neuen strategischen Regierungssysteme und -käufe.

Zusammen verändern die beiden das Verhältnis zwischen öffentlicher Stelle und Lieferant. Die Frage ist nicht mehr „nutzt Ihr System starke Verschlüsselung?“, sondern „können Sie die Verschlüsselung in Ihrem System in zwei Jahren ändern, ohne es zu ersetzen?“. Ein Anbieter, der auf einen einzigen fest eingebauten Algorithmus gebaut hat, wird zum Problem für die Stelle, die ihn gekauft hat.

Fünf Schritte, dieselben in Riad, Kairo, Dubai und Amman. Erstens Verschlüsselung in der Praxis inventarisieren: Algorithmen, Kurven, Schlüssel und Zertifikate in jedem System und jeder Anwendung, denn die meisten Organisationen wissen nicht, was sie haben. Zweitens Daten nach Lebensdauer klassifizieren: Ein Geheimnis, das zwanzig Jahre hält, braucht anderen Schutz als eine Browsersitzung. Drittens mit Systemen beginnen, die die gestrichenen Kurven nutzen, weil sie der Nichtkonformität am nächsten sind. Viertens Leistung testen, bevor ausgerollt wird, denn größere Schlüssel zeigen ihre Probleme auf kleinen Geräten und engen Netzen. Fünftens Krypto-Agilität in jeden neuen Vertrag schreiben, denn die echte Migration passiert im Vertrag, nicht in der Ankündigung.

Die regionale Lehre: Quantencomputing ist kein Thema für ein Hochschullabor mehr. Es ist eine Klausel in bindenden Standards und eine Zeile in öffentlichen Ausschreibungen. Eine Organisation, die wartet, bis Quantencomputer bereit sind, hat Verträge auf Algorithmen unterschrieben, die sie nicht ändern kann, und zahlt die gesamten Migrationskosten auf einmal.

Mehr auf dieser Website: Googles erweiterter Schutz, das Redmi Note 18 und das Galaxy S26 Defence.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
