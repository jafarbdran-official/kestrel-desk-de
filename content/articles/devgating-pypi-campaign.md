---
title: "Die DevGating-Kampagne auf PyPI nutzt die Python-Abhängigkeiten des Opfers als Entschlüsselungsschlüssel"
date: "2026-12-08"
category: "Schwachstellen"
slug: "devgating-pypi-campaign"
summary: "Die Island-Forscher Aidan Rivevo und Ofek Ronen dokumentierten eine aktive Kampagne im Python-Repository PyPI namens DevGating, die seit dem 25. September 2026 in vier Wellen und mit acht Paketen läuft."
cover: "/assets/covers/devgating-pypi-campaign.webp"
tags: ["Technik", "Schwachstellen"]
---

Die Malware leitet den Entschlüsselungsschlüssel vom Namen eines Moduls ab, das mit der Requests-Bibliothek in der Umgebung des Opfers geladen wird, und verteilt ihre Nutzlast auf zwei Pakete von verschiedenen Konten, sodass die Prüfung eines einzelnen nichts verrät. Das Frontpaket mailreader bietet einen funktionierenden E-Mail-Parser.

Nach dem Entschlüsseln sichert eine pth-Datei die Persistenz, und der Python-Code wird unter Linux aus dem Speicher ausgeführt und von einer Endpoint-Seite geladen. Eine frühere Welle hatte ein Fernsteuerungswerkzeug verteilt.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
