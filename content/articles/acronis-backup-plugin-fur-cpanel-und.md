---
title: "Acronis-Backup-Plugin für cPanel und Plesk von neuem Zero-Day getroffen, der bereits ausgenutzt wird"
date: "2026-12-06"
category: "Schwachstellen"
slug: "acronis-backup-plugin-fur-cpanel-und"
summary: "Acronis hat Notfall-Fixes für eine schwere Schwachstelle in seinem Backup-Plugin für die Hosting-Kontrollpanels cPanel und WHM veröffentlicht und sagt, Angreifer hätten sie ausgenutzt, bevor ein Patch existierte. Die US-Cybersicherheitsbehörde CISA hat die Schwachstelle in ihren Katalog bekanntermaßen ausgenutzter Schwachstellen (KEV) aufgenommen."
cover: "/assets/covers/acronis-backup-plugin-fur-cpanel-und.webp"
tags: ["Technik", "Schwachstellen"]
---

### Die Schwachstelle

Verfolgt als CVE-2026-87887 mit einem CVSS-Wert von 7,5, ist sie ein Problem unzureichender Autorisierung, das einem entfernten, nicht privilegierten Angreifer Zugriff auf sensible Informationen ermöglicht. Nach Angaben von SecurityWeek erfordert sie keine Benutzerinteraktion, die Angriffskomplexität ist niedrig, und sie berührt weder Integrität noch Verfügbarkeit. Acronis hat keine technischen Details veröffentlicht. Es sagt, die Ausnutzung wurde in „begrenzten, gezielten Angriffen“ gegen das cPanel- und WHM-Plugin beobachtet.

### Wer betroffen ist und wie man es behebt

Betroffen ist das cPanel- und WHM-Plugin vor Version 1.9.3.1031 sowie Version 1.9.4 bis Build 1.9.4.1022. Die Plesk-Erweiterung ist vor Build 1.8.12.659 betroffen. Fixes existieren für 1.9.3 und für Plesk. Nutzern von 1.9.4 wird geraten, auf 1.9.3 zurückzugehen und den Fix anzuwenden, bis ein gepatchter Build erscheint. Plesk-Nutzer, die das Update nicht im Erweiterungskatalog sehen, sollten es manuell installieren.

### Anzeichen einer Kompromittierung

Acronis empfiehlt, auf unerwartete Änderungen an Schutzplänen und auf unbekannte Pre- oder Post-Befehle in den Backup-Optionen zu prüfen. CISA setzte US-Bundesbehörden eine Frist bis zum 17. Dezember und forderte auch alle anderen zum Patchen auf.

Dies ist der zweite Zero-Day, den Acronis in etwa drei Monaten im selben Plugin behoben hat. Im September fixte es CVE-2026-87886, eine Schwachstelle unsicherer Dateiberechtigungen, die zu lokaler Rechteausweitung führt.

Meine Meinung: Backup-Plugins auf Hosting-Servern berühren Datenbanken, Postfächer und Website-Konten, also verdient eine Schwachstelle dort schnelles Handeln, selbst bei einem Wert von nur 7,5. Wenn du einen Server mit diesem Plugin betreibst, prüfe heute die Version und suche nach Änderungen an Schutzplänen, bevor du annimmst, das Update reiche.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
