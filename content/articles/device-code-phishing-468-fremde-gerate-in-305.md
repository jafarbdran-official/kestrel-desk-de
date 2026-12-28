---
title: "Device-Code-Phishing: 468 fremde Geräte in 305 Microsoft-365-Organisationen, und ein Passwortwechsel entfernt den Angreifer nicht"
date: "2026-12-13"
category: "Unternehmenssicherheit"
slug: "device-code-phishing-468-fremde-gerate-in-305"
summary: "Angreifer haben im November in einer Phishing-Kampagne 468 fremde Geräte in Microsoft-365-Umgebungen bei 305 Organisationen registriert und dabei 326 Nutzeridentitäten berührt, so Forscher von Huntress, deren Ergebnisse IANS am 10. Dezember veröffentlichte. Das Wichtige an der Kampagne ist nicht ihr Umfang, sondern dass ein Passwortwechsel nicht ausreichte, um die Angreifer zu entfernen."
cover: "/assets/covers/device-code-phishing-468-fremde-gerate-in-305.webp"
tags: ["Technik", "Unternehmenssicherheit"]
---

Gerade diese kleinen Details machen Erkennung möglich: ein seltsam benanntes Gerät erscheint in der Geräteliste, die IT hat es nie registriert, es wird nicht von einem bekannten Büro aus genutzt, und es beginnt, auf Dateien zuzugreifen, die sein Besitzer nie geöffnet hat. Erkennung setzt aber voraus, dass jemand hinsieht und dass es eine Referenzliste erlaubter Geräte gibt.

Wolfgang Goerlich von IANS erklärt, warum sich die Technik ausbreitet: Während Organisationen phishing-resistente Faktoren wie FIDO2 einführen, weichen Angreifer auf alternative legitime Anmeldewege aus, und der Device-Code-Flow ist einer der prominentesten. Jeff Brown, ebenfalls IANS, ergänzt, dass der Mitarbeiter sich tatsächlich auf der echten Microsoft-Seite anmeldet und dabei unwissentlich eine Sitzung bestätigt, die jemand anderes gestartet hat, und dass ein Passwort-Reset den Mitarbeiter an die Arbeit zurückbringt, während das Gerät des Angreifers registriert bleibt. Der Mitarbeiter hält den Vorfall damit für beendet, während das Sicherheitsteam keinen Nachweis darüber hat.

IANS empfiehlt drei Maßnahmen: die Device-Code-Authentifizierung einzuschränken, wo sie nicht gebraucht wird, verdächtige Geräteregistrierungen zu prüfen und das Entfernen fremder Geräte in die Verfahren zur Incident Response aufzunehmen. Die dritte wird in der Praxis am meisten vernachlässigt, weil die meisten Teams das Konto behandeln und nicht das Gerät.

Beunruhigend an dieser Angriffsart ist, dass sie keine Schwachstelle braucht. Es gibt keinen Microsoft-Fehler zu patchen und keine Fehlkonfiguration eines Servers zu beheben; der Flow funktioniert wie vorgesehen und der Nutzer hat getan, worum er gebeten wurde. Die einzige Verteidigung ist Politik: wer diesen Flow nutzen darf und wer nicht. Eine Organisation, die heute nicht weiß, ob sie ihn überhaupt erlaubt, ist exponiert, ohne es zu wissen. Und eine Kampagne, die in einem Monat 305 Organisationen erreicht, ist ein automatisierter Mechanismus, kein manueller Angriff auf ein einzelnes Unternehmen.

Praktisch sollte jede Organisation mit Microsoft 365 diese Woche eine Sache tun: die Liste der registrierten Geräte in Entra ID öffnen und mit dem abgleichen, was sie weiß. Jedes Gerät, dessen Inhaber und Zweck sich nicht erklären lassen, verdient Prüfung. Danach sollte die Richtlinie für bedingten Zugriff so angepasst werden, dass der Device-Code-Flow nur für Anwendungen gilt, die ihn wirklich brauchen, und der Rest blockiert wird.

Für normale Nutzer gilt eine einfache Regel: Gib keinen Code, den dir jemand geschickt hat, auf einer Anmeldeseite ein, und bestätige keine Sitzung, die du nicht selbst gestartet hast. Die Microsoft-Seite kann völlig echt sein, und genau deshalb funktioniert die Kampagne. Sicherheit entsteht hier nicht nur aus Vorsicht bei Links, sondern aus einer Frage: Wer hat diesen Vorgang gestartet?

Die tiefere Lehre ist, dass die Zwei-Faktor-Prüfung allein keine ausreichende Garantie mehr ist. Der Angreifer profitiert inzwischen vom zweiten Faktor, weil er das Passwort nicht stiehlt: Er bittet das Opfer, es in seinem Namen zu verwenden. Deshalb geht ernsthaftes Sicherheitsdenken über das Passwort hinaus: die Sitzung an ein bekanntes Gerät binden, Token-Laufzeiten verkürzen und beobachten, was nach der Anmeldung geschieht, nicht nur davor.

Automatische Übersetzung; nicht redaktionell geprüft. Maßgeblich ist die arabische Fassung.
