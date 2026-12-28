---
title: "CISA nimmt drei kritische PingIDM- und Azure-API-Management-Lücken in ihre Liste ausgenutzter Schwachstellen auf"
date: "2026-12-06"
category: "Schwachstellen"
slug: "cisa-nimmt-drei-kritische-pingidm-und"
summary: "Die US-Behörde für Cybersicherheit und Infrastrukturschutz (CISA) hat am Freitag drei Schwachstellen in Ping Identity PingIDM (früher ForgeRock Identity Management) und Microsoft Azure API Management in ihren Katalog bekanntermaßen ausgenutzter Schwachstellen (KEV) aufgenommen und Bundesbehörden eine Frist bis zum 7. Dezember 2026 zum Patchen gesetzt, so The Hacker News."
cover: "/assets/covers/cisa-nimmt-drei-kritische-pingidm-und.webp"
tags: ["Technik", "Schwachstellen"]
---

### Die drei Schwachstellen

CVE-2026-80325, bewertet mit 9,3, steckt in PingIDM und erlaubt einem authentifizierten Benutzer, über die Validierung von Policy-Objekten beliebige Skripte auf dem Server auszuführen und die Kontrolle über die Anwendung zu übernehmen. CVE-2026-80326, ebenfalls 9,3, erlaubt einem Benutzer mit niedrigeren Rechten, feldebene Zugriffskontrollen über das Kopieren verwalteter Objekte zu umgehen und erhöhte Rechte zu erlangen.

CVE-2026-139934, bewertet mit 9,8, steckt in Azure API Management. Sie erlaubt einem nicht authentifizierten entfernten Angreifer, präparierte Anfragen zu senden, um administrative Operationen auszuführen, einschließlich der Verwaltung von Zugangsschlüsseln. Betroffen ist nur der APIM-Classic-Tarif; die Tarife v2 und Consumption sind nicht betroffen.

### Was über die Ausnutzung bekannt ist

Weder CISA noch Ping Identity haben Kompromittierungsindikatoren, Opferdetails oder eine Zuordnung veröffentlicht. Der Sicherheitsforscher Bruno Mendes von Ethiack wird mit dem Finden und Melden der Schwachstellen genannt. Die Azure-Lücke wurde etwa eine Woche aufgenommen, nachdem Norwegens Nationale Sicherheitsbehörde (NSM) mitgeteilt hatte, sie werde gegen norwegische Energieunternehmen eingesetzt. Microsoft sagt, das Problem wurde am 19. November 2026 plattformseitig behoben; es gibt kein herunterladbares Update.

Meine Meinung: Wenn du PingIDM betreibst, prüfe deine Version und patche noch heute. Wenn du APIM Classic nutzt, bestätige den Fix-Status mit Microsoft und prüfe die Protokolle administrativer Operationen. Das sind Identitätssysteme und API-Gateways, und Kontrolle darüber bedeutet Schlüssel zum Netzwerk.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
