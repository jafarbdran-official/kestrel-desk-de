---
title: "Microsoft schließt über 1.300 Lücken am letzten Patch Tuesday 2026, zwei davon ausgenutzt und Exchange ohne dauerhaften Patch"
date: "2026-12-10"
category: "Schwachstellen"
slug: "microsoft-last-patch-tuesday-2026"
summary: "Microsoft veröffentlichte am Dienstag, 8. Dezember, Updates, die mehr als 1.300 Sicherheitslücken in Windows und der zugehörigen Software schließen, in der letzten Runde des «Patch Tuesday» 2026. Die Zahlen der Quellen weichen leicht voneinander ab: Krebs on Security nennt mindestens 1.326 Lücken, davon 105 als «kritisch» eingestuft, während CyberScoop und CSO Online 1.329 nennen."
cover: "/assets/covers/microsoft-last-patch-tuesday-2026.webp"
tags: ["Technik", "Schwachstellen"]
---

Microsoft veröffentlichte am Dienstag, 8. Dezember, Updates, die mehr als 1.300 Sicherheitslücken in Windows und der zugehörigen Software schließen, in der letzten Runde des «Patch Tuesday» 2026. Die Zahlen der Quellen weichen leicht voneinander ab: Krebs on Security nennt mindestens 1.326 Lücken, davon 105 als «kritisch» eingestuft, während CyberScoop und CSO Online 1.329 nennen. Krebs bezeichnet sie als die zweitgrößte Update-Runde der Firmengeschichte.

### Zwei tatsächlich ausgenutzte Lücken

Laut CyberScoop teilt das Unternehmen mit, dass bei zwei Lücken Hinweise auf tatsächliche Ausnutzung vorliegen: in Azure API Management (CVE-2026-139934, Rechteausweitung) und in Exchange Server (CVE-2026-145693, Identitätsfälschung). Die Versionshinweise beschreiben nicht, wer sie ausnutzte, gegen wen oder wie, sondern nur, dass die Ausnutzung beobachtet wurde.

Krebs beschreibt die Azure-Lücke mit 9,8 auf der CVSS-Skala und schreibt, Angreifer hätten damit Anmeldedaten von Programmierschnittstellen gestohlen, was betroffene Organisationen zwingt, diese Zugangsdaten auch nach dem Update zu erneuern. CyberScoop meldet, der Patch sei verfügbar.

Die Exchange-Lücke ist ein Cross-Site-Scripting-Fehler (XSS) in Outlook Web Access. Krebs zitiert Adam Barnett von Rapid7: Der Angreifer schickt eine E-Mail mit schädlichem Text an den Server, und wenn der Nutzer sie in Outlook im Web öffnet, kann der Angreifer als Opfer E-Mails lesen oder senden. CSO Online nennt sie die gefährlichste der Runde mit 9,3 und schreibt, das Unternehmen habe sie am Sonntag entdeckt. Laut Krebs gibt es noch keinen endgültigen Patch; das Unternehmen habe eine vorläufige Gegenmaßnahme wieder aktiviert, die es im Juli für eine frühere Lücke genutzt hatte, ohne Termin für den dauerhaften Patch zu nennen.

Krebs zitiert Chris Goettl von Ivanti zu den bekannten Nebenwirkungen dieser Maßnahme: Der Kalenderdruck aus Outlook Web Access funktioniere nicht, eingebettete Bilder würden teils nicht angezeigt, veröffentlichte Kalender könnten HTTP 500 zurückgeben, und die Zustandsprüfung «OWACalendar.Proxy» könne als nicht gesund erscheinen. Er sagte, Administratoren seien gebeten worden, die Maßnahme nach dem Juli-Update zu entfernen, die entfernte Maßnahme komme nicht von selbst zurück, und zuerst sei ihr Zustand auf jedem Server zu prüfen. Er ergänzte, Exchange Server 2016 und 2019 würden nie einen Patch erhalten, und die Empfehlung des Unternehmens sei, sie als dauerhaft exponiert zu betrachten. Das ist Goettls Aussage, wie Krebs sie wiedergibt.

### Zwei vor dem Patch offengelegte Lücken

Die Runde schließt zudem zwei Lücken, die vor dem Update öffentlich bekannt waren und für die keine Ausnutzung bekannt ist, so CSO Online. Die erste betrifft Entra Connect (CVE-2026-20961) und erlaubt es, wer lokale Active-Directory-Konten ändern kann, ein privilegiertes Cloud-Konto zu übernehmen und den Cloud-Tenant zu kontrollieren. Jack Bicer von Action1 erklärt, der Fehler liege in der «harten Zuordnung» zwischen lokalem und Cloud-Konto. Die zweite betrifft den Sprachausgabe-Bildschirmleser (CVE-2026-135312) und erlaubt es, wer physischen Zugang hat, den Sperrbildschirm zu umgehen. Beide gelten als «wichtig», nicht als «kritisch».

### Eine IIS-Lücke und eine einzige HTTP-Anfrage

Die Runde enthält den Patch für CVE-2026-142748, eine Lücke zur Remotecodeausführung im .NET Framework mit 9,8. Entdeckt hat sie Adam Cuez vom Team Searchlight Cyber, laut CyberScoop; sie betrifft IIS mit ASP.NET Framework und erlaubt einem nicht authentifizierten Angreifer, mit einer einzigen HTTP-Anfrage Code auszuführen. Searchlight sagt, es sei ein Logikfehler und kein Speicherfehler, bestätigt auf einer Neuinstallation mit Standardeinstellungen, und betreffe Windows Server von 2012 bis 2025. Das Unternehmen und OpenAI, deren Modelle bei der Suche halfen, teilten mit, sie hielten technische Details derzeit zurück, und gaben Gegenmaßnahmen an Cloudflare und Akamai weiter.

### Warum diese riesige Zahl?

CSO Online schreibt, Microsoft habe dieses Jahr knapp 6.500 Lücken geschlossen, 474 Prozent mehr als die 1.130 im Vorjahr und über dem bisherigen Rekord (1.261 im Jahr 2020). CyberScoop nennt insgesamt 6.861, ein Anstieg von über 439 Prozent. Der Unterschied zwischen beiden Zahlen liegt an der jeweiligen Zählweise, und in den beiden Quellen fand ich keine Erklärung dafür.

Beide Seiten zitieren Satnam Narang von Tenable: Künstliche Intelligenz habe die Lückensuche verändert, weil Forscher mit Grenz- und offenen Modellen schneller fündig werden, und was ein Jahresrekord war, sei zur Monatszahl geworden. Halte das Tempo an (etwa 1.269 Lücken im Monat), könne 2027 zwischen 12.000 und 15.000 Lücken bringen, doch sagte er, die Zahl der Lücken, die die meisten Organisationen tatsächlich betreffen, sei weit geringer. Andrew Grotto, Forscher an der Stanford University, sagte, die Rekordzahl warne vor dem Risiko, von wenigen Firmen abhängig zu sein.

### Meine Meinung

Dies ist meine persönliche Meinung. Ich halte die große Zahl für irreführend, wenn man sie allein liest, und das sagt Narang selbst. Wer ein Netz betreibt, muss keine 1.329 Einträge lesen, sondern drei oder vier: die Exchange-Lücke ohne endgültigen Patch, das Erneuern der Azure-Zugangsdaten und die IIS-Lücke, deren Details das Forscherteam derzeit zurückhält. Und ich finde bemerkenswert, dass gute und schlechte Nachricht aus denselben Werkzeugen kommen: KI-Modelle, die Lücken schneller finden, können Verteidiger und Angreifer nutzen. Und da Exchange 2016 und 2019 nicht gepatcht werden, sollte jeder, der sie betreibt, den Wechsel auf eine unterstützte Version planen.

Automatische Übersetzung des arabischen Originals; nicht von einem Redakteur geprüft. Die arabische Ausgabe ist die maßgebliche Fassung.
