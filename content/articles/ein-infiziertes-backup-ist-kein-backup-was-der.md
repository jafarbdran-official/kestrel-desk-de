---
title: "Ein infiziertes Backup ist kein Backup: Was der koreanische Bericht über den Angriff auf LG zeigt"
date: "2026-12-18"
category: "Unternehmenssicherheit"
slug: "ein-infiziertes-backup-ist-kein-backup-was-der"
summary: "Am 17. Dezember wurde ein von LG Electronics eingereichter KISA-Vorfallbericht öffentlich, den der Abgeordnete Kim Jang-kyom vom Ausschuss für Wissenschaft, IT, Rundfunk und Kommunikation der Nationalversammlung erhalten hatte. Der Bericht sagt, der Ransomware-Angriff habe nicht nur interne Server erreicht, sondern auch die Backups, die zu deren Wiederherstellung dienen sollten."
cover: "/assets/covers/ein-infiziertes-backup-ist-kein-backup-was-der.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Am 17. Dezember wurde ein von LG Electronics eingereichter KISA-Vorfallbericht öffentlich, den der Abgeordnete Kim Jang-kyom vom Ausschuss für Wissenschaft, IT, Rundfunk und Kommunikation der Nationalversammlung erhalten hatte. Der Bericht sagt, der Ransomware-Angriff habe nicht nur interne Server erreicht, sondern auch die Backups, die zu deren Wiederherstellung dienen sollten. Dieser eine Satz verdient einen Artikel, weil er die Annahme umstößt, auf der viele Führungskräfte ihre Strategie bauen: Wir haben ein Backup, also sind wir geschützt.

Es ist nicht der Vorfall bei LG Energy Solution, der vor zwei Wochen die Produktion in 15 Werken stoppte. Es ist ein getrennter Fall bei LG Electronics, und Koreas Ministerium für Wissenschaft und IT bewertete die Vorfälle bei LG Electronics, LG CNS und LG Energy Solution als zusammenhängend und bildete am 11. Dezember ein gemeinsames öffentlich-privates Untersuchungsteam.

Laut Bericht verbreitete sich die Ransomware über Cloud-PCs einer Tochtergesellschaft in interne Server und in die arbeitsbezogenen Cloud-PCs von LG Electronics selbst, also virtuelle Desktops, die von einem zentralen Rechenzentrum gestreamt werden. Der Bericht stellt fest, dass auch die Wiederherstellungs-Backups infiziert wurden.

Die Zeitleiste ist konkret. LG Electronics erfasste den Vorfall am 7. Dezember um 20:43 und erkannte ihn um 21:54, eine Lücke von einer Stunde und 11 Minuten. Am selben Morgen hatte das Unternehmen Führungskräften und Mitarbeitern mitgeteilt, die Cloud-PC-Dienste würden für Sicherheitsprüfungen ausgesetzt. LG CNS, das die arbeitsbezogenen Cloud-PCs in den Konzern-Gesellschaften betreibt, sah am 6. Dezember um 11:42 ungewöhnliche Aktivität auf einem Management-Server, rund 33 Stunden und eine Minute bevor LG Electronics Schaden erfasste. Nachdem festgestellt wurde, dass Administratorpasswörter für Management-Server und Speichergeräte geändert worden waren, blockierte und isolierte es die betroffenen Systeme. Am 7. Dezember sagte LG CNS, Systeme bei einigen Gesellschaften seien wiederhergestellt und liefen; am Abend erlitt LG Electronics den Ransomware-Schaden.

Dreiunddreißig Stunden zwischen einer Anomalie auf einem Management-Server und erfasstem Schaden bei einer Tochter. Diese Lücke ist kein Verwaltungsdetail; dort sitzt der Fehler. In Netzen, die eine Management-Schicht teilen, liegt das Risiko nicht in jeder Firma einzeln, sondern in der Schicht, aus der alle verwaltet werden. Ein Management-Server, der die Passwörter für Management-Server und Speichergeräte hält, ist der Schlüssel, der jede Tür öffnet, und wer ihn erreicht, muss nicht jede Firma angreifen, sondern nur Passwörter ändern und sich bewegen.

Hier zählen die Cloud-PCs. Ein virtueller Desktop wirkt für den Nutzer wie eine eigene Maschine, ist aber eine Sitzung auf einem zentralen Server. Werden diese Sitzungen auf derselben Ebene verwaltet wie die Server selbst, braucht der Wechsel von einer Maschine zur anderen kein neues Phishing, nur eine Berechtigung. Deshalb beschreibt der Bericht Verbreitung über Cloud-PCs einer Tochter: Der Weg war kein Fehler in einer Anwendung, sondern übermäßiges Vertrauen in eine geteilte Schicht.

Der praktischste Befund ist, dass die Backups im Umfang der Infektion lagen. Das passiert, wenn Backups im selben Netz liegen, mit denselben Konten verwaltet und auf Geräten gespeichert werden, die über dieselbe Konsole erreichbar sind. Dann ist das Backup kein Sicherheitsnetz, sondern eine zweite Kopie des Problems.

Der Test, der beide Zustände trennt, ist einfach: Kann ein Angreifer mit Administratorrechten im Netz die Backups löschen oder verschlüsseln? Ist die Antwort ja, ist das Backup in keinem Sicherheitssinn ein Backup. Eines, das funktioniert, lebt unter getrennter Authentifizierung, in einem Konto, das nicht für die tägliche Arbeit genutzt wird, idealerweise für einen Zeitraum unveränderlich oder ganz offline. Und der echte Test ist nicht „haben wir eine Kopie?“, sondern „haben wir daraus wiederhergestellt, von Grund auf, wie lange dauerte es, und haben wir dabei das Administratorkonto vermieden?“.

Der Bericht lässt zwei Fragen offen, laut DFIR Wire: ob LG Electronics zu den Gesellschaften gehörte, deren Systeme am 7. Dezember wiederhergestellt wurden, und ob der Wiederherstellungsprozess selbst half, die Ransomware zu verbreiten. Die zweite ist völlig berechtigt. Ein verschlüsseltes oder kompromittiertes System wieder online zu bringen kann es mit geteilter Infrastruktur verbinden, und war die Kopie infiziert, wird Wiederherstellung zur Reinfektion.

Ein Wiederherstellungsplan ist deshalb kein technischer Schritt, sondern eine Entscheidung über die Reihenfolge: welches System zuerst zurückkommt, mit welchem Netz es sich verbindet, wer prüft, dass es sauber ist, bevor es verbunden wird, und wer die Befugnis hat, die Wiederherstellung zu stoppen, wenn neue Zeichen auftauchen. Unternehmen, die Wiederherstellung nur nach Geschäftswichtigkeit planen, entdecken mitten im Vorfall, dass die richtige Reihenfolge nach Sauberkeit geht, nicht nach Wichtigkeit.

### Was eine Organisation mit virtuellen Desktops tun sollte

Fünf Schritte, alle vor einem Vorfall möglich. Erstens die Management-Schicht der virtuellen Desktops vom Arbeitsnetz trennen und nur aus einem dedizierten Managementnetz mit starker Authentifizierung erreichen. Zweitens keine Passwörter von Speicher-Servern in dem System speichern, aus dem alles verwaltet wird, denn das macht einen Einbruch zum totalen. Drittens unter getrennter Authentifizierung sichern, mit einer Kopie unveränderlich oder offline. Viertens einen dokumentierten Wiederherstellungstest mit gemessener Zeit durchführen, denn ein ungeprüfter Plan ist kein Plan. Fünftens Massenverschlüsselung überwachen, da Ransomware meist über ein Muster erkannt wird: schnell wechselnde Dateien, neue Endungen, stoppen­de Dienste.

Dieser Vorfall ist nicht koreanisch und betrifft nicht eine Firma. Die arabische Region bewegt sich schnell zu virtuellen Desktops und Cloud-Computing in Banken, Telekom und Verwaltung, und viele dieser Projekte laufen mit einem Budget, das auf Leistung und Kosten fokussiert ist, sodass die Management-Schicht der letzte Punkt im Vertrag ist. Der koreanische Fall sagt, die Management-Schicht ist der erste Punkt: Wer sie kontrolliert, muss nicht alle angreifen, nur alle verwalten. Und ein Backup, das vom selben Ort aus verwaltet wird, ist kein Backup, sondern ein Versprechen, das im schlimmsten Moment bricht.

Mehr auf dieser Website: Googles erweiterter Schutz, das Redmi Note 18 und der russische Versuch gegen Signal-Konten.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
