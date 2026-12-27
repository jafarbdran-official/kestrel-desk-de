---
title: "WhatsApp auf dem iPhone: Ein Konto verschickt Nachrichten in deinem Namen, die Liste verknüpfter Geräte ist leer, und niemand warnt"
date: "2026-12-27"
category: "Schwachstellen"
slug: "whatsapp-zero-click-ios16"
summary: "In wenigen Tagen im Mai 2026 erhielten Menschen in Italien Nachrichten von Bekannten, die fragten: Warum bittest du mich um eine Überweisung? Die Frage war berechtigt, denn die Nachrichten kamen tatsächlich von ihren Nummern, aus ihren eigenen WhatsApp-Konten, und sie hatten nichts geschrieben. Seltsamer war, dass sie im Bereich für verknüpfte Geräte kein fremdes Gerät fanden, keine neue Sitzung, "
cover: "/assets/covers/whatsapp-zero-click-ios16.webp"
tags: ["WhatsApp", "iPhone", "Zero-Click", "Apple", "Telefonsicherheit", "Finanzbetrug"]
---

In wenigen Tagen im Mai 2026 erhielten Menschen in Italien Nachrichten von Bekannten, die fragten: Warum bittest du mich um eine Überweisung? Die Frage war berechtigt, denn die Nachrichten kamen tatsächlich von ihren Nummern, aus ihren eigenen WhatsApp-Konten, und sie hatten nichts geschrieben. Seltsamer war, dass sie im Bereich für verknüpfte Geräte kein fremdes Gerät fanden, keine neue Sitzung, keine Spur eines Eindringlings. Ein Konto, das von anderswo arbeitet, und ein Bildschirm, der sagt, alles sei normal.

Diese Fälle erreichten Forenser, das italienische Unternehmen für digitale Forensik, das seine Analyse am 22. Mai 2026 veröffentlichte, und wurden später von nationalen Stellen aufgenommen: Spaniens nationales Zentrum für Cybersicherheit veröffentlichte am 28. August 2026 eine Analyse, eine thailändische Stelle gab am 26. Mai 2026 eine Warnung heraus, und auf Schwachstellen spezialisierte Medien verfolgten den Fall.

### Was die Untersuchung fand

Forenser sammelte Fälle, die sich auffallend glichen. Alle waren iPhones, vom 8 bis zum 14, darunter X, XR, XS, 11, SE, 12 und 13, alle mit irgendeiner Version von iOS 16. Die Angreifer schrieben nur aktuelle Kontakte an, also Menschen, mit denen der Kontoinhaber zuletzt gesprochen hatte, und erreichten keine älteren oder archivierten Gespräche. Sie baten um Überweisungen. Und keiner der Kontoinhaber berichtete, etwas getan zu haben, das Zugang erlaubt hätte: kein gescannter Code, kein weitergegebener Bestätigungscode, kein gekoppeltes Gerät.

Das unterscheidet den Fall von der bekannten Methode des Geister-Pairings, bei der der Angreifer das Opfer überredet, einen Code zu scannen oder einen Bestätigungscode zu schicken. Hier gibt es überhaupt keine Handlung des Opfers, weshalb die Analyse zu dem Schluss kam, es sei ein Zero-Click-Angriff, das heißt, die Ausnutzung geschieht, bevor der Nutzer etwas sieht, das er ablehnen könnte.

Der technische Beleg kam aus den Systemprotokollen einer forensischen Kopie eines Geräts. Die Analysten fanden in den WhatsApp-Protokollen eine fortlaufende Folge von Resync-Ereignissen, als würde die App ihre Sitzung mit den WhatsApp-Servern immer wieder neu aushandeln. Das ist kein normales Verhalten, es ist die Spur zweier Endpunkte, die um dieselbe Sitzung konkurrieren, das Telefon des Besitzers und eine weitere Sitzung, die offen bleiben will. Daneben erschienen Fehler bei der Bildverarbeitung, ein Detail, das zur ersten Schwachstelle führen sollte.

### Die Kette hinter der Hypothese

Die Untersuchung verband die Fälle mit einer Kette aus zwei bekannten Schwachstellen, beide 2025 geschlossen, doch Geräte, die auf einer alten Version von iOS 16 blieben, blieben exponiert.

Die erste ist von Apple, bekannt als CVE-2025-43300, ein Out-of-Bounds-Write in der ImageIO-Komponente für die Bildverarbeitung, das heißt, ein sorgfältig gebautes Bild kann den Speicher des Geräts beschädigen. Apple erklärte in seiner Mitteilung, es sei ein Bericht bekannt, wonach das Problem in einem extrem ausgefeilten Angriff gegen bestimmte Einzelpersonen ausgenutzt worden sein könnte. Geschlossen wurde es in Updates vom August und September 2025, darunter eine Version für ältere Geräte, die nicht auf neuere Systemversionen wechseln können.

Die zweite ist von WhatsApp, bekannt als CVE-2025-55177, die die WhatsApp-Mitteilung als unvollständige Autorisierung von Synchronisierungsnachrichten verknüpfter Geräte in der iPhone-App vor Version 2.25.21.73 beschreibt, und vor 2.25.21.78 in der Business-App und der Mac-App, und die es einem unbeteiligten Nutzer ermöglicht haben könnte, die Verarbeitung von Inhalten von einer vom Angreifer gewählten Adresse auf dem Zielgerät auszulösen. WhatsApp ergänzt, es schätze, dass diese Schwachstelle in Kombination mit einer Schwachstelle auf Betriebssystemebene auf Apple-Plattformen in einem ausgefeilten Angriff gegen bestimmte Nutzer ausgenutzt worden sein könnte.

Lies beide Sätze zusammen: ein Fehler, der das Gerät zur Verarbeitung von Inhalten drängt, und ein Fehler in der Bildverarbeitung, der zu Speicherbeschädigung wird. Das bedeutet Kette in dieser Angriffsklasse, wo ein Fehler nicht reicht und zwei kombiniert werden, um einen Schritt zu überwinden, der den Nutzer zuvor schützte.

### Warum kein fremdes Gerät erschien

Das ist der Punkt, der das Opfer verwirrt und das Bestreiten des Vorfalls leicht macht. Der Bereich für verknüpfte Geräte ist dafür gebaut, auf bekanntem Weg gekoppelte Sitzungen zu zeigen, und hier wurde die Sitzung nicht als verknüpftes Gerät im üblichen Sinn registriert, sie erschien in den Protokollen als Wettstreit um dieselbe Sitzung. Das Fehlen eines fremden Geräts ist also kein Unschuldsbeweis, es ist Teil der Funktionsweise, und die praktische Lehre lautet, dass fehlende Spuren keine Sicherheit sind.

### Wer tatsächlich exponiert ist

Zuerst exponiert ist, wer ein iPhone vom 8 bis 14 mit iOS 16 besitzt und weder System noch App aktualisiert hat. Das ist keine kleine Gruppe: Geräte wie das iPhone 8 und das iPhone X können nicht auf neuere Versionen von Apples System wechseln und bleiben im 16-Zweig, weshalb Apple im September 2025 eigens ein Update für diesen Zweig veröffentlichte. Ein altes Gerät ist also nicht nur ein langsames Gerät, sondern eines, das keine Korrekturen mehr erhält, wenn der Besitzer sie nicht selbst installiert.

Die zweite Gruppe ist, wer glaubt, das betreffe Italien. Die Fälle wurden in Italien erfasst, weil ein italienisches Untersuchungsunternehmen sie gesammelt hat, nicht weil der Angriff italienisch ist. Die Schwachstellen waren weltweit bekannt, und die Lage alter Geräte in der arabischen Region unterscheidet sich nicht von anderswo.

Nicht im selben Sinn exponiert sind Nutzer eines neueren iPhone mit aktuellem System und aktueller App sowie Android-Nutzer, denn die beschriebene Kette betrifft Apples Plattform und die App darauf. Das macht Android nicht gegen alles sicher, nur dass dieser konkrete Angriff nicht darauf zutrifft.

### Was der Nutzer heute tut

Zuerst und vor allem System und App aktualisieren. Nur WhatsApp zu aktualisieren reicht nicht, wenn der erste Fehler im System liegt, und nur das System zu aktualisieren reicht nicht, wenn der zweite in der App liegt, weshalb der Rat, beides zu aktualisieren, wiederholt wird.

Zweitens die Bestätigung in zwei Schritten mit PIN in WhatsApp einschalten. Sie verhindert diese Art der Ausnutzung nicht, aber sie verhindert die gefährlichste Folge danach: dass die Nummer auf einem anderen Gerät neu registriert wird.

Drittens Chats sperren. Das Forenser-Team beobachtete, dass gesperrte Chats vom Angreifer weder gelesen noch an ihre Besitzer beschrieben werden konnten, und das genügt als Grund, Gespräche mit sensiblen oder beruflichen Informationen zu sperren.

Viertens die unbefugte Sitzung ausstoßen. Forenser sagt, wirksam erschien in den untersuchten Fällen das Aktualisieren der App oder ihre Installation auf einem neuen Gerät mit neuer Authentifizierung. Durch diese Tür kommt die Maßnahme herein, die unter Leuten kursiert: sich vom Android-Telefon aus anzumelden und dann zum iPhone zurückzukehren, was im Kern eine neue Authentifizierung auf einem anderen Gerät ist. Wichtig ist, es klar zu sagen: WhatsApp hat diese Maßnahme nicht als bestätigte Lösung veröffentlicht, und die Quelle, die sie beschreibt, ist eine forensische Untersuchung einer begrenzten Zahl von Fällen, sie ist daher als Vorsichtsmaßnahme und nicht als Garantie zu empfehlen, während das Aktualisieren von System und App die bestätigte Maßnahme bleibt.

Fünftens Kontakte warnen. Das Opfer weiß meist nicht, wer die Nachrichten erhielt, und das Beste ist eine klare Nachricht: Wenn eine Nachricht von meiner Nummer Geld verlangt, ist sie nicht von mir.

Sechstens für den, der die Bitte erhält: Jede Bitte um eine Überweisung über WhatsApp wird durch einen direkten Anruf geprüft, nicht durch Antworten im selben Chat, denn die Antwort kann der Angreifer lesen, ohne dass sie den Kontoinhaber erreicht. Dieser Punkt allein verhindert viel Schaden, denn die ganze Kette endet bei einer Überweisung.

### Was unbekannt bleibt

Drei Dinge können die verfügbaren Quellen nicht klären. Erstens hat WhatsApp keine Erklärung veröffentlicht, die bestätigt, dass die Fälle von Mai 2026 dieselbe 2025 geschlossene Kette sind, und der Zusammenhang ist bislang eine technische Hypothese einer forensischen Untersuchung, auf die sich eine nationale Stelle stützt, keine Bestätigung des Unternehmens. Zweitens ist nicht bestimmt, wer hinter dem Angriff steht, es gibt keine offizielle Zuschreibung. Drittens ist nicht vollständig dokumentiert, was nach dem Eindringen geschah: ob es auf aktuelle Chats beschränkt blieb, ob nie geschriebene Nachrichten gelesen wurden und ob nach dem Update eine Spur blieb.

2025, als die Schwachstelle geschlossen wurde, erklärte WhatsApp, es habe weniger als zweihundert Nutzer benachrichtigt, die es für möglicherweise betroffen hielt, und Apple erklärte, die Ausnutzung sei ausgefeilt gewesen und habe sich gegen bestimmte Einzelpersonen gerichtet. Das stellt den Angriff in die Kategorie der gezielten Auswahl und nicht der breiten Streuung, ein Unterschied, der dem gewöhnlichen Leser wichtig ist: Nicht jeder Nutzer ist ein Ziel, aber jeder Nutzer kann die Tür mit einem Update schließen, das Minuten kostet.
