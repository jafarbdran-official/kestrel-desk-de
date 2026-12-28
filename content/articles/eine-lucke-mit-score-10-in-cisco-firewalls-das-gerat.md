---
title: "Eine Lücke mit Score 10 in Cisco-Firewalls: Das Gerät, das die Tür bewacht, ist die Tür"
date: "2026-12-18"
category: "Schwachstellen"
slug: "eine-lucke-mit-score-10-in-cisco-firewalls-das-gerat"
summary: "Am 16. Dezember veröffentlichte Cisco einen Sicherheitshinweis: Angreifer hätten eine kritische Lücke in den Secure-Firewall-Geräten ausgenutzt, sowohl in der ASA- als auch in der FTD-Reihe, geführt als CVE-2026-131524 mit Score 10 von 10, so SecurityWeek."
cover: "/assets/covers/eine-lucke-mit-score-10-in-cisco-firewalls-das-gerat.webp"
tags: ["Technik", "Schwachstellen"]
---

Am 16. Dezember veröffentlichte Cisco einen Sicherheitshinweis: Angreifer hätten eine kritische Lücke in den Secure-Firewall-Geräten ausgenutzt, sowohl in der ASA- als auch in der FTD-Reihe, geführt als CVE-2026-131524 mit Score 10 von 10, so SecurityWeek. Das Unternehmen nennt als Ursache unsachgemäßen Umgang mit einem internen Puffer, und eine gebaute HTTP-Anfrage könne das Gerät zum Absturz bringen oder Code mit Root-Rechten ausführen.

Was diese Lücke von Hunderten ähnlichen unterscheidet, ist nicht ihr Score, sondern ihre Position. Das betroffene Gerät ist dasselbe, das VPN-Verbindungen terminiert, das Tor, durch das Beschäftigte ins interne Netz gehen. Sitzt die Lücke im VPN-Dienst dieses Geräts, muss der Angreifer keinen Weg nach innen suchen; er steht auf der Schwelle, die alle gebaut haben, um hineinzukommen.

Das Unternehmen definierte die Exposition eng, und das verdient Aufmerksamkeit: nur Geräte in einer anfälligen Version mit bestimmten aktivierten Konfigurationen, nämlich IKEv2-Remote-Access-VPN mit Client-Diensten oder die SSL-VPN-Funktion. Es sagte, es gebe keinen Workaround, der das Patchen vermeidet. Das heißt: Die erste Aufgabe ist nicht Patchen, sondern Inventur: Bietet unser Gerät diesen Dienst überhaupt an? Viele Organisationen kaufen eine Firewall mit Funktionen, die sie nie nutzen, und wissen nicht, welche aktiv sind, bis jemand fragt.

Cisco erklärte im Hinweis, sein Product Security Incident Response Team habe im November 2026 „von aktiver Ausnutzung dieser Schwachstelle erfahren“. Die Lücke zwischen Kenntnis und Ankündigung ist ein voller Monat, und diese Lücke sollte gelesen statt übergangen werden. Das Unternehmen sagte nicht, wer hinter dem Angriff steht, wie viele Organisationen getroffen wurden oder wann die Intrusionen begannen. Ein Leser sollte verstehen: Schweigen zu diesen Details in einem technischen Hinweis ist kein Versehen, sondern Teil eines technischen Hinweises.

CISA setzte die Lücke am selben Tag auf die Liste bekannter ausgenutzter Schwachstellen und verpflichtete Bundesbehörden, bis 19. Dezember zu patchen, mit „forensischer Triage“, also einer Prüfung, ob ein Angreifer vor dem Patch tatsächlich hineinkam. Der Unterschied zwischen Patchen und Prüfen ist der zwischen Türschließen und Wissen, wer hindurchging, und die neue US-Direktive verlangt nun beides.

Behoben wurde die Lücke im September, in den ASA-Versionen 9.16.4.103, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 und 9.24.1.26 sowie in FTD-Versionen von 7.0.10 bis 10.1.0. Cisco sagte, das Firewall Management Center sei nicht betroffen. Hier zeigt sich der häufigste praktische Fehler: Eine Organisation patchte im September, fühlte sich fertig, und dann kam im November die Ausnutzung. Der Patch zwei Monate früher war nicht der Fehler; das Gefühl, die Sache sei erledigt, war es.

Der gefährlichste Teil des Hinweises ist der, den wenige lesen: Die Härtungsversionen vom September schützen nicht gegen vier weitere Lücken von Forschern bei Armadin und WatchTowr, die Geräte mit aktivem SSL-VPN und einer Tunnelgruppe mit interaktiver Authentifizierung betreffen. Die erste erlaubt, eine SSL-VPN-Verbindung zu erhalten und sich ohne Authentifizierung zu verbinden, CVE-2026-131525. Die zweite erlaubt, den laufenden Anmeldeversuch eines anderen Nutzers zu kapern und sich ohne Passwort zu verbinden, CVE-2026-131527. Die dritte erlaubt, die Anmeldung eines anderen Nutzers abzubrechen, CVE-2026-131526. Die vierte erlaubt, eine ausstehende VPN-Sitzung eines anderen Nutzers zu kapern, CVE-2026-131529.

Diese vier bedeuten: Ein Gerät mit einer Codeausführungs-Lücke hat an derselben Tür auch Lücken zur Umgehung der Authentifizierung. Die zweite ist im praktischen Einsatz die schlimmste, weil sie weder Passwort noch Geheimnis braucht, nur das Warten, dass ein Beschäftigter mit der Anmeldung beginnt, und dann das Übernehmen des Versuchs. Das Ergebnis: Wer auf die September-Version patcht, sagt sich, geschützt zu sein, und ist es nicht.

Das Unternehmen veröffentlichte Korrekturen für diese vier in ASA 9.20.4.54, 9.22.3.50 und 9.24.10.3 sowie Hotfixes für FTD mit den Nummern 7.4.12-HZ-3, 7.6.10-ES-1, 10.1.1-F-2 und 10.1.1-E-1, und sagte, es habe auch den Cloud-Dienst Secure Access gepatcht und wisse von keiner Ausnutzung dieser vier. Heise merkte an, dass Angriffe um Oktober auf eine SSL-VPN-Lücke in Cisco-Firewalls zielten, was diese Kette zeitlich verbindet.

Die Entscheidung eines Netzverantwortlichen lässt sich in fünf Punkten sagen. Erstens nicht auf die erste korrigierte Version patchen, sondern auf die neueste, denn die erste erschien, bevor die anderen vier gefunden wurden. Zweitens inventarisieren, wer Remote-Access-VPN wirklich nutzt, denn eine ungenutzte Konfiguration kann standardmäßig aktiv sein. Drittens das Gerät prüfen statt die Lücke: seltsame VPN-Sitzungen, neue Benutzerkonten, Lücken in Authentifizierungsprotokollen. Viertens jedes Passwort und Dienstkonto zurücksetzen, das durch dieses Gerät lief, denn ein Gerät mit so viel Autorität weiß viel. Fünftens einen festen Termin für die Prüfung von Releases setzen, denn Edge-Lücken kommen nicht nur einmal.

Die Gruppe, die sich sicher glaubt, ist vermutlich am meisten exponiert: die Organisation, die für alle Remote-Mitarbeiter von einem einzigen VPN abhängt und keinen alternativen Weg hat. Sie kann den Dienst nicht abschalten, bis sie patcht, denn Abschalten heißt Arbeit abschalten. Firmen mit Alternative, etwa einem modernen Access-Gateway oder einer Übergangsroute, entscheiden schnell; ohne Alternative entscheiden sie spät.

Der Score verdient eine Pause. Eine 10 bedeutet das Maximum, aber nicht, dass jedes Gerät exponiert ist, denn das Unternehmen nannte spezifische Konfigurationen als Bedingung. Dieser scheinbare Widerspruch zieht sich durch jede solche Lücke: Die Zahl spricht vom schlimmsten Fall, der Text von einem engeren. Ein guter Leser liest beides und fragt, ob seine Konfiguration im Bereich liegt, und antwortet nicht aus dem Gedächtnis.

Was unbekannt bleibt, sollte gesagt werden: wer die Lücke ausnutzte, wie viele Organisationen getroffen wurden und ob die anderen vier in freier Wildbahn genutzt wurden. Gesichert ist, dass eine Firewall mit einer 10 in ihrem VPN-Dienst einen Monat vor der Ankündigung ausgenutzt wurde, dass der September-Patch nicht reichte und dass das Gerät, das die Tür bewacht, die Tür war.

Mehr auf dieser Website: ZTE kehrt nach Syrien zurück, Googles erweiterter Schutz und quantenresistente Verschlüsselung.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
