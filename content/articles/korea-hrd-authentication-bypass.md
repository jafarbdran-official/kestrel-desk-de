---
title: "Südkorea: 80.000 Nutzer auf zwei staatlichen Jobportalen, und die Lücke war eine Umgehung der Authentifizierung"
date: "2026-12-27"
category: "Datenlecks"
slug: "korea-hrd-authentication-bypass"
summary: "Der Human Resources Development Service of Korea, eine Agentur des Arbeitsministeriums, meldete am 20. Dezember, die Daten von 80.839 Nutzern seiner Websites National Competency Standards und Job Competency Bank seien nach einem externen Angriff auf beide Seiten geleakt."
cover: "/assets/covers/korea-hrd-authentication-bypass.webp"
tags: ["Technik", "Datenlecks"]
---

Das technische Detail der Erklärung ist das wichtigste: Am 18. Dezember gegen 9:42 Uhr entdeckte die Agentur Anzeichen eines externen Versuchs, auf personenbezogene Nutzerdaten zuzugreifen, «ohne die üblichen Authentifizierungsverfahren zu durchlaufen». Das Problem war also kein gestohlenes Passwort, sondern ein Pfad im System, der Daten lesen lässt, ohne den Leser zu fragen, wer er ist. Die Agentur blockierte den anormalen Weg sofort, meldete den Vorfall den zuständigen Stellen, richtete einen Krisenstab ein und benachrichtigte die Betroffenen am 20. Dezember per SMS und E-Mail.

Das heißt, es ist die Art von Fehler, die keine Spur in den Anmeldeprotokollen der Nutzer hinterlässt, weil der Nutzer nie Teil des Vorgangs war. Deshalb hängt die Entdeckung von Musterüberwachung ab, nicht von einer Nutzerbeschwerde oder einer Warnung über ein geleaktes Passwort.

Wer ist tatsächlich betroffen? Nicht, wessen Passwort gestohlen wurde, sondern wessen Akte in einer Liste erschien. Die neun Felder enthalten keine geheime Nummer, reichen aber, um ein vollständiges Bild eines Menschen zu bauen: Name, Alter, Geschlecht, Adresse, Telefon und Position. Das letzte Feld ist in diesem Zusammenhang am gefährlichsten, weil beide Websites für Arbeitssuchende und für Inhaber beruflicher Zertifikate existieren. Das Leck sagt nicht «das ist eine Person», es sagt «diese Person sucht Arbeit und arbeitet derzeit an einem bestimmten Ort».

Es lohnt zu wissen, warum diese Websites zählen: Die National Competency Standards sind ein Rahmen, den öffentliche Einrichtungen bei der Einstellung nutzen, und die Job Competency Bank sammelt Zertifikate, Kurse und Ausbildungsverlauf einer Person. Die Akte ist nicht nur eine Identifikation, sondern ein vollständiger Berufsverlauf, der sich nutzen lässt, um eine Qualifikation vorzutäuschen oder zu behaupten, jemand habe ein Zertifikat, das er nie erworben hat.

Diese Art von Daten ist im Beschäftigungskontext gefährlicher als ein Passwort, weil sie berührt, was ihr Inhaber nicht mehr verbergen kann: Wer still Arbeit suchte, ohne Wissen des Arbeitgebers, ist nun exponiert, und wer eine bestimmte öffentliche Stelle innehat, dessen Name und Titel sind nun für jeden erreichbar, der ihn imitieren oder eine überzeugende Phishing-Mail bauen will.

Die Entscheidung, die ein Technikverantwortlicher einer öffentlichen Stelle braucht, beginnt an einem Punkt: Authentifizierung ist nicht der Anmeldebildschirm. Erstens: jeden Pfad erfassen, der personenbezogene Daten zurückgibt, und bei jedem fragen, ob er prüft, wer fragt, oder darauf vertraut, dass der Link unbekannt ist. Zweitens: Anfragen ohne authentifizierte Sitzung überwachen, denn ein Anstieg oder die Wiederholung in einem Muster ist ein Signal, das in Anmeldeprotokollen nicht zu lesen ist. Drittens: die zurückgegebenen Felder auf das reduzieren, was die Ansicht braucht, denn ein nicht zurückgegebenes Feld kann nicht gestohlen werden. Viertens: der Zeitpunkt der Benachrichtigung, und die Agentur handelte hier gut, indem sie binnen zwei Tagen benachrichtigte, denn schnelle Information ist der Unterschied zwischen einem Nutzer, der auf eine verdächtige Nachricht vorbereitet ist, und einem, der sie öffnet.

Eine Unterscheidung ist wichtig: Die geleakten Daten sind keine Zugangsdaten und reichen allein nicht, um ein Konto zu übernehmen. Sie reichen aber, um eine Nachricht zu bauen, die wie von der Agentur aussieht und «Profil vervollständigen» oder «Zertifikat aktualisieren» verlangt. Die Agentur teilte mit, alle per SMS und E-Mail informiert zu haben, was heißt: Jede spätere Nachricht, die mehr verlangt, ist nicht von ihr.

Betroffene können heute eines tun: mit einer Nachricht rechnen, die ihre Position genau nennt. Eine Nachricht, die die aktuelle Stelle kennt und «Zertifikat aktualisieren» oder «Akte vervollständigen» verlangt, ist die, bei der man innehalten sollte, nicht die, die man schnell öffnet, weil sie vertraut wirkt. Eine Agentur, die per SMS und E-Mail informiert hat, braucht danach keinen anderen Kanal.

Der Kontext, der daraus ein Muster macht: zwei staatliche Websites in einem Land, in einer Woche, auf zwei verschiedene Arten angegriffen, die eine über Entwürfe nie eingereichter Anträge, die andere über einen Lesepfad ohne Authentifizierung. Beide haben eine Ursache: eine Schnittstellenschicht, die mehr Daten zurückgibt als nötig, mit mehr Vertrauen als verdient.

Und wir sollten sagen, was die Erklärung nicht sagt: nichts über den Angreifer, nichts über die Dauer, nichts über frühere gescheiterte Versuche und nichts darüber, wie lange der Pfad vor dem 18. Dezember offen war. Die Agentur prüft nach eigenen Angaben weitere Schäden.

Die praktische Lehre für alle, die heute einen öffentlichen Dienst bauen: Jeder Pfad, der personenbezogene Daten zurückgibt, sollte vor dem Start zwei Fragen beantworten, wer bist du, und warum brauchst du dieses Feld. Ein Pfad, der die erste mit «niemand» beantwortet, ist eine Schwachstelle, die noch nicht gefunden wurde.

Cover-Beschreibung (Stil 2, kein Quelltext, nur das Logo): ein schlichtes Büro in einer Berufsbildungseinrichtung, ein Bildschirm mit einer Namensliste, ein leerer Stuhl daneben, ohne Menschen und ohne Logos.
