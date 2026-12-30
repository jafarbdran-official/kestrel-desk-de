---
title: "Citrix: Ein Angriff am Heiligabend legte die Schlüssel der Geräteverwaltung offen"
date: "2026-12-30T10:56:06+03:00"
category: "أمن الشركات"
slug: "citrix-endpoint-management-cloud-breach"
summary: "Citrix erklärte am Montag, dem 28. Dezember, ein Angreifer sei am 24. Dezember in die Produktionsumgebung des Clouddienstes Citrix Endpoint Management gelangt und habe Kundendaten kopiert, darunter Zugangsdaten, API-Schlüssel und Zertifikate. Der Erstzugang gehe auf die Ausnutzun"
cover: "/assets/covers/citrix-endpoint-management-cloud-breach.webp"
tags: ["Citrix", "Geräteverwaltung", "Schlüsselrotation", "Apache-Axis-Lücke", "Zertifikate", "Phishing", "Infrastruktur"]
---

Citrix erklärte am Montag, dem 28. Dezember, ein Angreifer sei am 24. Dezember in die Produktionsumgebung des Clouddienstes Citrix Endpoint Management gelangt und habe Kundendaten kopiert, darunter Zugangsdaten, API-Schlüssel und Zertifikate. Der Erstzugang gehe auf die Ausnutzung einer Schwachstelle in einer Apache-Axis-Komponente zurück, geführt als CVE-2026-90436, die unauthentifizierte Codeausführung in Produkten erlaubt, die noch das eingestellte Axis 1.x nutzen.

Die Lücke ist weder neu noch unbekannt. Sie wurde am 6. November veröffentlicht, am 18. November in den Katalog ausgenutzter Schwachstellen der US-Cyberbehörde aufgenommen und war zuvor bei Angriffen auf Atlassian Confluence Data Center und N-able N-central zu sehen. Was Citrix traf, war kein Zero-Day, sondern eine bekannte Lücke mit verfügbarem Patch, die über eine alte Komponente irgendwo im Stack einen großen Clouddienst erreichte.

Was genau wurde entwendet? Laut Erklärung und einem separaten Hinweis: Dienst-Zugangsdaten, Kundendatenbanken, Sicherungen und Angaben zu registrierten Geräten. Im Einzelnen: Benutzernamen, E-Mail-Adressen und Mobilnummern, Gerätedetails einschließlich Standortverlauf, Verzeichnis- und Gateway-Einstellungen sowie die im Dienst konfigurierten Zugangsdaten, Token, Zertifikate und Schlüssel. Citrix formulierte einen Satz, der innehalten lässt: „Wir behandeln jeden im Dienst gespeicherten Zugangsdatum und Schlüssel eines betroffenen Kunden als offengelegt, einschließlich verschlüsselter Werte.“

Dieser Satz ist der Kern des Problems, denn ein Geräteverwaltungsdienst ist kein Verwaltungswerkzeug, sondern ein Schlüsseltresor. Er hält das Bindekonto zum Active Directory, Gerätezertifikate, die an Tausende Geräte verteilten WLAN- und VPN-Passwörter und die Richtlinien, die bestimmen, was auf einem Telefon oder Laptop erlaubt ist. Wer den Inhalt dieses Tresors hat, muss das Gerät eines Mitarbeiters nicht angreifen, er kann ihm eine Richtlinie, ein Zertifikat oder ein Netzprofil schicken.

Citrix erklärte, den Zugang gesperrt, die Umgebung auf neuen Servern neu aufgebaut, die eigenen Secrets rotiert, betroffene Kunden direkt informiert, die verwundbare Komponente entfernt und einen Patch für XenMobile Server veröffentlicht zu haben, die lokal installierte Variante. Die Ausnutzung der Lücke sei auf ungeschützten XenMobile-Server-Instanzen beobachtet worden, eigene Installationen seien am Cloud-Angriff nicht beteiligt gewesen. Eine Zuordnung zu einer bekannten Gruppe gebe es nicht, ebenso wenig Hinweise auf Zugriff auf andere Produkte oder Dienste des Unternehmens oder seiner Muttergesellschaft.

Die Organisation, die sich außerhalb des Rahmens glaubt, ist jedes Unternehmen, das einen Clouddienst zur Verwaltung der Mitarbeitergeräte nutzt und ihn als technisches Werkzeug statt als sensiblen Wert behandelt. Sie überwacht den Dienst nicht wie ihre Server, rotiert Schlüssel nicht nach Plan und weiß nicht, wie viele Geräte letzte Woche registriert wurden.

Die Entscheidung lautet nicht „Passwort ändern“, sondern geordnete Rotation, und die Reihenfolge entscheidet, ob die Arbeit echt oder kosmetisch ist. Erstens: Zugriffstoken und API-Schlüssel im Dienst, weil sie die Verwaltungsschnittstellen öffnen. Zweitens: die Zertifikate jeder Instanz, ersetzt und nicht nur erneuert, wenn ihre privaten Schlüssel in einem offenen Speicher lagen. Drittens: die dem Dienst oder über ihn vergebenen Active-Directory- und Entra-ID-Zugangsdaten, weil sie die Identität selbst öffnen. Viertens: Passwörter in Geräterichtlinien, einschließlich WLAN und VPN, weil sie auf jedem registrierten Gerät liegen. Fünftens: Prüfung der seit dem 24. Dezember registrierten Geräte und Konten auf eine Anmeldung, die Ihre Teams nicht vorgenommen haben.

Hinzu kommt, was viele auslassen: die Belegschaft warnen. Wer Name, E-Mail, Telefonnummer und Standortverlauf hat, kann eine überzeugende Phishing-Nachricht im Namen der IT bauen, die „Gerät bestätigen“ oder „neu registrieren“ über einen Link verlangt. Sie kommt eine Woche nach dem Vorfall, wenn alle glauben, es sei vorbei.

Die weitere Lehre: Geräteverwaltung ist eine obere Schicht der Identität geworden, kein Anhängsel. Wer Resilienz plant, sollte vor dem Vorfall fragen: Können wir alles in unserem Verwaltungsdienst an einem Tag rotieren? Lautet die Antwort nein, liegt das Problem nicht bei Citrix.
