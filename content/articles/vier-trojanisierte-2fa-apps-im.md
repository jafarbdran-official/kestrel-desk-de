---
title: "Vier trojanisierte 2FA-Apps im Microsoft Store versteckten Hintertüren und infizierten etwa 220 Opfer"
date: "2026-12-06"
category: "Schwachstellen"
slug: "vier-trojanisierte-2fa-apps-im"
summary: "Forscher von Unit 42 bei Palo Alto Networks fanden heraus, dass vier trojanisierte Apps, die zwischen September und November 2026 im Microsoft Store veröffentlicht wurden, Hintertüren versteckten, so SecurityOnline. Die Forscher verfolgten 220 aktive Opfer, bevor Microsoft alle vier Apps entfernte."
cover: "/assets/covers/vier-trojanisierte-2fa-apps-im.webp"
tags: ["Technik", "Schwachstellen"]
---

### Die Apps und die zwei Wellen

Die Apps sind 2FA Code Engine, Velora Auth, Vespera Auth und Ascalora. Die ersten drei gaben sich als lokale Zwei-Faktor-Authentifizierungswerkzeuge aus, während Ascalora sich als Bildwerkzeug ausgab. Die Kampagne lief in zwei Wellen: Vom 22. September bis 15. Oktober nutzte ein Win32-Paket namens 2FA Code Engine einen signierten Drittanbieter-Installer, und nach dessen Entfernung wechselte die Gruppe zu drei Electron-Apps.

### Wie sie funktionierten

Die Apps der zweiten Welle funktionierten wie versprochen und zeigten echte Authentifizierungscodes oder Bildwerkzeuge als Tarnung, während sie bösartigen Code in einer 182 MB großen Electron-Hülle versteckten, um Scans zu verlangsamen. Die Opfer kamen über Anzeigen oder Links bei der Suche nach „authenticator“ und landeten auf echten Store-Seiten.

Laut der Tabelle, die die Seite veröffentlichte, umfassten die Fähigkeiten Sandbox-Ausbruch über die Fähigkeit runFullTrust, Antivirus-Prüfungen, eine Defender-Ausnahme für das Laufwerk C:, einen Telegram-Command-and-Control-Lookup und Reserve-Implantate.

Meine Meinung: Eine Microsoft-Signatur auf einer Datei garantiert nicht, dass die App sauber ist. Wenn du eine dieser vier installiert hast, behandle das Gerät als kompromittiert, ändere Passwörter von einem sauberen Gerät aus und verlasse dich nicht auf eine Authenticator-App eines Herausgebers, den du nicht kennst.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
