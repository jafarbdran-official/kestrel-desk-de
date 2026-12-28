---
title: "WhatsApp-Sitzungsdiebstahl: Abmelden reicht nicht mehr, und das Dokument, das du öffnest, erteilt Administratorrechte"
date: "2026-12-25"
category: "Unternehmenssicherheit"
slug: "whatsapp-sitzungsdiebstahl-abmelden"
summary: "Die Forschungseinheit von Acronis veröffentlichte Einzelheiten einer großen Operation zum Diebstahl von WhatsApp-Konten, die sich gegen kleine und mittlere Unternehmen im asiatisch-pazifischen Raum richtet, besonders in Südostasien, wie The Hacker News am 23. Dezember berichtete."
cover: "/assets/covers/whatsapp-sitzungsdiebstahl-abmelden.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Die Forschungseinheit von Acronis veröffentlichte Einzelheiten einer großen Operation zum Diebstahl von WhatsApp-Konten, die sich gegen kleine und mittlere Unternehmen im asiatisch-pazifischen Raum richtet, besonders in Südostasien, wie The Hacker News am 23. Dezember berichtete. Der Forscher der Einheit, Oleg Ishanov, sagte, ein einzelner Akteur oder eine kleine Gruppe übernehme Firmenkonten bei WhatsApp über einen einzigen kompromittierten Agenten, versende gefälschte Rechnungen an Kunden und stehle danach Informationen zu E-Mail-, Cloud- und Bankkonten.

Die Methode beginnt mit einem gefälschten Geschäftsdokument, das über WhatsApp eintrifft und beim Öffnen über WhatsApp Web oder die Desktop-App ein legitimes Fernzugriffsprogramm installiert, den Agenten ManageEngine Endpoint Central. Dieser Agent verbindet sich mit einem entfernten Server, den der Angreifer steuert, und von dort wird die WhatsApp-Web-Sitzung des Opfers mit zuvor nicht dokumentierten Werkzeugen namens WA Extractor und WA Sync kopiert, wodurch das Konto des Opfers in die Hände des Angreifers gerät, ohne Passwort, ohne Einmalcode und ohne QR-Scan. Die älteste Serverinfrastruktur dieser Art stammt von Mai 2026, zwischen Juni und Oktober kamen neue Server hinzu, und es wurden rund fünfzig bösartige Serveradressen gezählt.

Die technische Voraussetzung verdient Erklärung, weil sie kein Fehler in WhatsApp ist: Das Vertrauen in WhatsApp Web ist kein Passwort, das jedes Mal abgefragt wird, sondern eine im Browser gespeicherte Sitzung. Wer die Dateien des Browsers auf einem Rechner liest, liest die Sitzung und kann sie in seinen eigenen Browser laden, sodass das System ihn als Kontoinhaber sieht. Deshalb sagen die Forscher, eine gestohlene Sitzung könne Minuten nach der Entnahme in Gebrauch sein, und deshalb bleibt WA Sync nicht bei der WhatsApp-Sitzung stehen, sondern sammelt alle Browser-Cookies und gespeicherten Passwörter und legt damit E-Mail, Bank und Cloud auf demselben Weg offen.

Der Einstieg ist kein komplexer Exploit, sondern ein menschliches Ja: Das gefälschte Dokument verlangt über die Windows-Benutzerkontensteuerung Administratorrechte, wiederholt die Anfrage bis zu hundert Mal, und einige Varianten nutzen eine bekannte Technik, um diese Abfrage zu umgehen. Wer Ja klickt, gibt einem legitimen Programm genug Rechte für alles Folgende, und das ist das Beunruhigendste am Fall: Die Werkzeuge sind nicht alle für sich bösartig, ein bekanntes Endpoint-Management-Werkzeug, Systemwerkzeuge und ein Geschäftsdokument.

Wer ist hier tatsächlich exponiert? Der Beschäftigte, der WhatsApp Web oder die Desktop-App auf einem Windows-Rechner nutzt und Geschäftsdokumente von Kunden oder Lieferanten öffnet, in einem kleinen Unternehmen ohne Technikteam, das einen legitimen Management-Agenten von einem gefälschten unterscheidet. Wer sich für exponiert hält und es nicht ist, sind Menschen, die WhatsApp nur am Telefon nutzen und die Webversion nie öffnen: Dieser Weg braucht einen Rechner und ein installiertes Programm, keine Nachricht auf einem Telefon.

Die leicht übersehene Folge ist, dass das gestohlene Konto zur Ausweitung des Angriffs dient: Gefälschte Rechnungen gehen an Stellen, die dem Konto vertrauen, die Nachricht kommt also von einem Absender, den das neue Opfer kennt, und die Infektion wandert durch genau das Vertrauen, auf dem das Geschäft aufgebaut ist.

Die Entscheidung, die ein Verantwortlicher eines kleinen oder mittleren Unternehmens treffen sollte, lässt sich in vier Punkten fassen. Erstens keine Administratorrechte für ein Dokument: Erscheint beim Öffnen einer Geschäftsdatei die Benutzerkontensteuerung, ist das Grund genug anzuhalten, und ein Beschäftigter darf nicht Ja zu einer Anfrage klicken, die er nicht versteht. Zweitens die WhatsApp-Web-Sitzung als Zugangsdaten behandeln: ungenutzte Sitzungen regelmäßig beenden, verknüpfte Geräte in den Einstellungen prüfen und WhatsApp Web in einem separaten Browserprofil ohne gespeicherte Passwörter halten. Drittens nicht genehmigte Installationen von Fernzugriffswerkzeugen überwachen, denn der Angreifer nutzt hier ein legitimes Werkzeug und braucht keine Schadsoftware für den Anfang. Viertens einen schriftlichen Reaktionsplan, der weiß, dass Abmelden bei WhatsApp nicht reicht, weil der Agent auf dem Rechner bleibt und für eine neue Sitzung zurückkehrt, und der erste Schritt das Gerät zu isolieren und den Agenten zu entfernen ist, bevor alle Sitzungen und Passwörter neu ausgestellt werden.

Es gibt eine Lehre über das Vertrauen in den Arbeitskanal selbst: Unternehmen in der Region nutzen WhatsApp als Hauptgeschäftskanal, deshalb braucht dieses Angriffsmuster keine Übersetzung, denn eine gefälschte Rechnung auf WhatsApp ist für niemanden fremd. Der Unterschied ist, dass die Person, die das Dokument öffnet, wissen muss, dass seine Herkunft nicht zwingend derjenige ist, der im Gespräch erscheint.

Was wir nicht wissen: wie viele Unternehmen betroffen waren, wie viel gestohlen wurde, ob die Konten für tatsächliche Geldtransfers genutzt wurden und ob das Unternehmen selbst eine förmliche Warnung an die Nutzer veröffentlicht hat. Was wir wissen: Die Infrastruktur steht noch, die Forscher zählten rund fünfzig Server, und diese Art von Operation misst sich daran, wie viele Ja geklickt haben, nicht daran, wie viele eine Firewall durchbrochen haben.

### Verwandte Artikel

Der Preis ist normal geworden: Warum die Regel „zu billig heißt Betrug“ nicht mehr gilt

Zwei Datenlecks in Asien: SOOP meldet 668 durch SQL-Injection exponierte Mitglieder, Atlas Kitchen warnt Gäste in Singapur

Marokko: Die Festnahme des Kazu-Betreibers gibt die Daten von 100.000 Patienten nicht zurück, und das ist die Lehre
