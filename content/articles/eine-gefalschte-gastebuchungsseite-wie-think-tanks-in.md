---
title: "Eine gefälschte Gästebuchungsseite: Wie Think Tanks in der Sprache von Presseinladungen angegriffen werden"
date: "2026-12-18"
category: "Unternehmenssicherheit"
slug: "eine-gefalschte-gastebuchungsseite-wie-think-tanks-in"
summary: "Am 17. Dezember veröffentlichte die Cybersecurity-Firma Iru einen Bericht über eine Spionagekampagne, die sie mit mittlerer Zuversicht einer mit der iranischen Regierung verbundenen Gruppe zuschreibt und die sich über Seiten, die CBS News und dem Atlantic Council ähneln, gegen Forscher und ehemalige Amtsträger richtet, darunter gefälschte Gästebuchungs- und Meeting-Anmeldeformulare."
cover: "/assets/covers/eine-gefalschte-gastebuchungsseite-wie-think-tanks-in.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Am 17. Dezember veröffentlichte die Cybersecurity-Firma Iru einen Bericht über eine Spionagekampagne, die sie mit mittlerer Zuversicht einer mit der iranischen Regierung verbundenen Gruppe zuschreibt und die sich über Seiten, die CBS News und dem Atlantic Council ähneln, gegen Forscher und ehemalige Amtsträger richtet, darunter gefälschte Gästebuchungs- und Meeting-Anmeldeformulare. Der Bericht, aufgegriffen von CyberScoop und DFIR Wire, beschreibt eine Kampagne, die die Firma RandApp nennt und die eine Hintertür namens DotNetAgent ausliefere, mit Zustelldaten bis zurück in den Juli.

Aufmerksamkeit verdient nicht die Malware, sondern der Köder. Eine Forscherin an einem Think Tank oder ein ehemaliger Amtsträger, der im Fernsehen auftritt, wird regelmäßig eingeladen, in Medien zu kommentieren. In Kriegszeiten suchen Redaktionen und Politikzentren Iran-Experten, echte Einladungen kommen also oft. Darunter kommt eine von einer Seite, die wie CBS News aussieht und den Empfänger bittet, ein Gästebuchungsformular auszufüllen. An ihrer Form unterscheidet sich nichts von den Einladungen, die er jede Woche bekommt.

Laut Bericht baute die Kampagne Seiten, die CBS News und dem Atlantic Council ähnelten, und nutzte später die erste, um ein gefälschtes Gästeeinladungsformular zu hosten. Iru-Forscher Cristian Molina schrieb, die Firma schätze „mit hoher Zuversicht, dass die Kampagne gebaut wurde, um Think-Tank-Fellows, ehemalige Amtsträger und externe Experten zu erreichen, die Medien um Kommentar bitten“, und beide Köder hätten sich um Gästeeinladungen gedreht. CBS News, der Atlantic Council und die RAND Corporation bestätigten, keine Verbindung zur Kampagne zu haben, so die Firma.

Der Name RandApp stammt von einer Datei, die die gefälschten Seiten an Macs ausliefern. Das ist keine zufällige Wahl: Forscher und Policy-Fellows nutzen Macs stark, und Überwachungssoftware auf macOS ist seltener als auf Windows, die Risikoerwartung des Ziels ist also geringer.

### Die Zeitleiste: Die Infrastruktur folgt dem Kriegskalender

Der wichtigste Teil des Berichts sind seine Daten. Die Registrierung der Kampagnendomains begann am 17. Februar, kurz bevor die US-israelischen Angriffe auf Iran begannen, und lief bis Ende Juli. Weitere Aktivität kam am 20. Mai, während eine US-Seeblockade iranischer Häfen und ein Waffenstillstand zugleich in Kraft waren. VirusTotal sah einen RandApp-Build erstmals am 5. Juli, drei Tage bevor der Waffenstillstand zusammenbrach. Molina schrieb, „die Infrastruktur der Kampagne folgt dem Kriegskalender“.

Dieser Satz ist die Analyse. Eine gewöhnliche kriminelle Kampagne wählt Ziele nach Geld; eine an einen Nachrichtendienst gebundene Spionagekampagne wählt sie nach dem Bedarf dieses Dienstes in einem bestimmten politischen Moment. Domains vor den Angriffen zu registrieren bedeutet Vorbereitung, und im Juli zu bauen bedeutet, jemand wollte Zugang zu Experten in dem Moment, in dem ihre Meinung wertvoll wurde. Das Muster beweist nicht, wer dahintersteckt, aber es erklärt, warum dies mehr Ernst verdient als ein gewöhnlicher Phishing-Vorfall.

### Warum „füge diesen Befehl ein“ schlimmer ist als „klicke diesen Link“

Die hier genutzte Technik heißt ClickFix, oder „einfügen zum Reparieren“. Die Gästebuchungsseite fragt nicht nach einem Passwort. Sie fragt nach etwas, das technisch und notwendig wirkt: Terminal öffnen oder das Windows-Ausführen-Feld, und den folgenden Befehl einfügen, um die Buchung zu bestätigen oder das Meeting freizuschalten. Danach lädt der Befehl die Hintertür herunter und führt sie mit den Rechten des Nutzers selbst aus.

Diese Methode umgeht viel von dem Schutz, der um Links gebaut ist: keine Datei wird per Klick geladen, keine Browserwarnung erscheint, kein Anhang wird gescannt. Der Befehl wirkt auf den Nutzer wie ein legitimer technischer Schritt, deshalb funktioniert es. Irus Rat ist deutlich: Sicherheitsteams von Think Tanks, Politikorganisationen und Medien, die zu Iran-Politik arbeiten, sollten jede Meeting- oder Gästebuchungsseite, die Besucher bittet, einen Befehl in Terminal oder Ausführen einzufügen, als bösartig behandeln.

Die Kampagne richtet sich, wie beschrieben, an ein englischsprachiges Umfeld, aber das Modell lässt sich direkt ins Arabische übertragen. Forschungszentren in Beirut, Amman, Doha und Kairo, Journalisten, die über Iran und die Region berichten, und ehemalige Amtsträger, die im Fernsehen auftreten, erhalten Interview-Einladungen und Anmeldeformulare. Was sie vom amerikanischen Ziel trennt, ist die Sprache, nicht die Logik.

In dieser Region kommt eine Schicht hinzu: Viele dieser Institutionen arbeiten mit kleinen Budgets, ohne eigenes Sicherheitsteam, mit geteilten Geräten und Forschern, die private Konten für die Arbeit nutzen. Das macht den Köder wirksamer, weil der Empfänger der Einladung auch derjenige ist, der entscheidet, ob der Link sicher ist.

Vier Maßnahmen helfen einem kleinen Forschungszentrum wie einer großen Institution. Erstens eine schriftliche Regel, dass jede Gäste- oder Meeting-Einladung über einen vorab bekannten Kanal geprüft wird, nicht über den Link selbst: die Telefonnummer der Koordination, die offizielle Website, eine bekannte Mailadresse. Zweitens ein Verbot, Befehle einzufügen, als Richtlinie, und Schulung der Forscher, dass jede Seite, die einen Befehl im Terminal verlangt, ein Angriff ist. Drittens Trennung sensibler Arbeitsgeräte vom alltäglichen Browsen und Schutz auf Macs wie auf Windows. Viertens Beobachtung verdächtiger Domains mit Namen von Medien und Think Tanks, denn deren Registrierung Wochen im Voraus macht den Köder möglich.

Hier wurde kein Server kompromittiert und kein massenhafter Passwortdiebstahl begangen; der Beruf des Opfers wurde zur Waffe. Wer es gewohnt ist, zu Kommentaren eingeladen zu werden, wird eine weitere Einladung nicht seltsam finden. Verteidigung kommt bei dieser Angriffsart nicht von einer Firewall, sondern von einer Gewohnheit: über einen bekannten Kanal prüfen, bevor geklickt oder eingefügt wird. Wer glaubt, die Gefahr beginne beim Anblick einer seltsamen Datei, sollte wissen: Heute beginnt sie bei einer Einladung, die gewöhnlich aussieht.

Mehr auf dieser Website: Googles erweiterter Schutz, die Kameras von Apple Home und das Galaxy S26 Defence.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
