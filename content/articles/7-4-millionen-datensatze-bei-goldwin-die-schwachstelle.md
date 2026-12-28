---
title: "7,4 Millionen Datensätze bei Goldwin: Die Schwachstelle war die Brücke, nicht das Schaufenster"
date: "2026-12-17"
category: "Unternehmenssicherheit"
slug: "7-4-millionen-datensatze-bei-goldwin-die-schwachstelle"
summary: "Am späten Abend des 4. Dezember entdeckte Goldwin, das japanische Unternehmen hinter The North Face, Helly Hansen und Canterbury in Japan, einen unbefugten Zugriff auf sein E-Commerce-System. Vor dem Morgengrauen des 5. Dezember kappte es den externen Zugang und schaltete die Dienste ab. Am 11."
cover: "/assets/covers/7-4-millionen-datensatze-bei-goldwin-die-schwachstelle.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Am späten Abend des 4. Dezember entdeckte Goldwin, das japanische Unternehmen hinter The North Face, Helly Hansen und Canterbury in Japan, einen unbefugten Zugriff auf sein E-Commerce-System. Vor dem Morgengrauen des 5. Dezember kappte es den externen Zugang und schaltete die Dienste ab. Am 11. Dezember kamen externe Ermittler zu dem Schluss, dass Kundendaten aus der Datenbank extrahiert worden waren und ein Teil davon das Netz wahrscheinlich verlassen hatte. Am 16. Dezember veröffentlichte das Unternehmen seinen dritten Bericht: bis zu 7.443.198 Datensätze, mit dem Einstiegspunkt im System, das den Datenaustausch zwischen dem Onlineshop und externen Systemen abwickelt.

### Die Brücke, nicht das Schaufenster

Das ist der wichtige technische Befund, und er wiederholt sich über Vorfälle hinweg. Die Oberfläche, die ein Kunde sieht, ist meist gehärtet, mit Firewall, Überwachung und Updates. Die Integrationsschicht, die den Shop mit Lager, Kundenbindungssystem, Zahlungen und Versand verbindet, läuft dahinter mit weitreichenden Rechten, ohne dass jemand hinsieht, und mit dünnen Protokollen. Ein Angreifer muss das Schaufenster nicht aufbrechen, wenn eine Hintertür hineinverdrahtet ist.

Goldwin benannte diese Schicht als Ursache: das System für den Datenaustausch zwischen der E-Commerce-Plattform und externen Systemen. Eine konkrete Schwachstelle nannte es nicht, was die Frage des Einstiegs offenlässt. Gestohlene Zugangsdaten, ein ungeschütztes Dienstkonto oder eine API ohne ausreichende Authentifizierung passen alle zur Beschreibung.

### Die Zahl ist nicht die Zahl der Menschen

Die möglicherweise abgeflossenen Daten: Namen samt japanischer Kana-Lesung, Anschriften, Telefonnummern, E-Mail-Adressen, Geburtsdaten, Geschlecht, Mitgliedsnummern, Login-IDs, gehashte Passwörter, Bestelldaten und -beträge sowie die letzten vier Ziffern der Karten einiger Kunden. Vollständige Kartennummern, Ablaufdaten und Sicherheitscodes seien nicht betroffen, so das Unternehmen.

Der Umfang reicht weiter als die heutigen Käufer. Er umfasst alle, die je im Shop gekauft haben, auch Menschen, die ihr Konto geschlossen haben, und er umfasst Lieferanschriften, sodass auch Personen betroffen sind, die sich nie registriert haben. Die Zahl 7,44 Millionen zählt Datensätze, nicht Menschen, und das sagt das Unternehmen ausdrücklich. Der Unterschied ist nicht kosmetisch: Die Zahl der Menschen entscheidet, wer einen Brief bekommt und wer ein Konto beobachten muss.

### Was ohne vollständige Karte gefährlich bleibt

Das Fehlen vollständiger Kartennummern senkt das Risiko direkten Zahlungsbetrugs, beseitigt es aber nicht. Ein Name in japanischer Schrift mit exakter Anschrift, Geburtsdatum und Telefonnummer genügt in Japan für eine überzeugende Identitätstäuschung, weil diese Felder bei Banken und Händlern zur Kundenprüfung dienen. Kommen Login-ID und gehashtes Passwort hinzu, wird der Vorfall auch zum Problem der Passwortwiederverwendung, wenn der Hash alt oder ungesalzen ist. Welcher verwendet wurde, sagt das Unternehmen nicht.

Die Hash-Frage ist kein Detail. Ein Passwort mit einem schnellen Alt-Algorithmus wie MD5 oder SHA-1 fällt auf moderner Hardware in Stunden, besonders wenn es kurz ist. bcrypt oder Argon2 machen das Knacken teuer. Das Unternehmen nennt den Algorithmus nicht, und genau das entscheidet, ob Kunden ihr Passwort überall ändern müssen, wo sie es wiederverwendet haben.

### Dreizehn Tage offline

Die Chronologie erzählt die halbe Geschichte. Erkennung am 4. Dezember, Eindämmung am 5., Bewertung der Ermittler am 11., dritter Bericht am 16., und der Shop wieder online um 10:00 am 17. Dreizehn Tage ohne Onlineverkauf im größten Einkaufsmonat des Jahres, mit weiteren ausgesetzten Diensten: Filialreservierungen, individuelle Druckaufträge, Werbedisplays in den Filialen und Teile der Apps der vier Marken.

Das zeigt die Kosten eines verbreiteten Designs: eine Kundenidentität für vier Marken. Effizient zu bauen und risikokonzentrierend. Ein einziger Fehler in der gemeinsamen Schicht stoppte die Anmeldungen bei The North Face, Helly Hansen, Neutralworks und Canterbury gleichzeitig.

Die Reaktion war am Anfang schnell und am Ende langsam. Erkennung um zehn Uhr abends und Eindämmung vor dem Morgengrauen sind wenige Stunden, was gut ist. Die Extraktion zu bestätigen dauerte sechs Tage, der Verkauf wieder anzulaufen dreizehn. Das ist für digitale Forensik normal, die rekonstruieren muss, was vor der Eindämmung geschah, bedeutet aber auch, dass jeder zusätzliche Tag den Händler kostet und nicht den Angreifer.

### Was das Unternehmen gut machte und was fehlt

Goldwin veröffentlichte drei Berichte in zehn Tagen, mit Daten und Ursachen, nannte, was nicht entwendet wurde ebenso wie was, und erklärte, dass es keine Kontodaten, Kartendaten oder PIN per Telefon oder E-Mail erfragen wird. Das ist ein besserer Offenlegungsstandard als bei vielen Firmen.

Drei Fragen bleiben. Erstens: wie viele Menschen statt wie viele Datensätze. Zweitens: ob die gehashten Passwörter stark genug gesalzen sind, um dem Knacken zu widerstehen. Drittens: ob auch die anderen Integrationssysteme geprüft wurden oder nur die Tür geschlossen wurde, die der Angreifer benutzte.

Hinzu kommt die Benachrichtigungsfrage. In der Praxis bevorzugen große japanische Unternehmen die frühe freiwillige Offenlegung, weil Verzögerung zu einer größeren Geschichte wird. Goldwin tat das, hat aber noch nicht gesagt, wie Briefe jemanden erreichen, der vor Jahren einmal gekauft hat und kein aktiver Kunde mehr ist, oder die Menschen hinter Lieferanschriften, deren E-Mail-Adressen es womöglich gar nicht hat.

### Die Lehre für den Handel

Der Vorfall sagt nicht, dass das Schaufenster vernachlässigt wurde. Er sagt, dass die mittlere Schicht zwischen den Systemen die Prüfung braucht: minimale Rechte für Integrationskonten, Rotation von Geheimnissen, Protokollierung jeder großen Datenbankabfrage und Überwachung der Daten, die das Netz verlassen, nicht nur des einlaufenden Verkehrs.

Für Kunden ist der unmittelbare Schritt einfach: Passwort ändern, wenn das Konto noch existiert, es nirgends sonst wiederverwenden und jede japanischsprachige Nachricht mit exaktem Namen und Anschrift als verdächtig behandeln, bis das Gegenteil bewiesen ist.

Mehr auf dieser Website: die Buchungen von Frontier auf dem Server des Angreifers, die Panne bei Pizza Hut Japan und die Panne bei CDS Superstores.
