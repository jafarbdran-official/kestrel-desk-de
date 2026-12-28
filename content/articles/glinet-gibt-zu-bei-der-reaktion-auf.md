---
title: "GL.iNet gibt zu, bei der Reaktion auf eine Sicherheitslücke Reverse Shells auf Kundenroutern eingesetzt zu haben"
date: "2026-12-06"
category: "Schwachstellen"
slug: "glinet-gibt-zu-bei-der-reaktion-auf"
summary: "GL.iNet hat bestätigt, dass es bei der Reaktion auf eine Sicherheitsverletzung im November Reverse-Shell-Verbindungen zu Kundenroutern geöffnet hat, und zwar über eine IP-Adresse, die Forscher zuvor als verdächtig markiert hatten, so BleepingComputer."
cover: "/assets/covers/glinet-gibt-zu-bei-der-reaktion-auf.webp"
tags: ["Technik", "Schwachstellen"]
---

### Hintergrund

Im November nutzten Hacker eine Schwachstelle in der Fernverwaltungsplattform GoodCloud aus, um Router und KVM-Geräte von Kunden mit maßgeschneiderter Malware zu infizieren. Kunden und Forscher fanden Infektionen und Reverse Shells mit Root-Rechten zu 170.39.226.219, von der angenommen wurde, dass sie den Angreifern gehört.

Forscher von RemoteToHome Consulting meldeten verdächtige Aktivitäten auf 152 von 183 untersuchten Routern, darunter 24 mit Reverse Shells auf Root-Ebene, 47 mit einer älteren persistenten Hintertür und 81 mit Anzeichen ferner Befehlsausführung.

### Das Eingeständnis des Unternehmens

In einem Update vom 4. Dezember sagte GL.iNet, die Verbindungen zu derselben Adresse zwischen dem 20. November, 19:13 UTC, und dem 21. November, 12:57 UTC, einschließlich der Reverse Shells, seien Teil der eigenen Untersuchung und Behebung gewesen, und Port 5088 sei zur Gerätereparatur verwendet worden. Das Unternehmen räumte ein, dass die Verbindungen Sicherheitswarnungen ausgelöst haben könnten.

Die Offenlegung wirft Fragen dazu auf, wie das Unternehmen aus der Ferne auf Geräte im Besitz von Kunden zugegriffen hat, ob die Nutzer das autorisiert hatten und ob die Geräte dadurch einem zusätzlichen Risiko ausgesetzt wurden.

Meine Meinung: Selbst wenn das Ziel die Reparatur war, schwächt Root-Zugriff ohne klare Zustimmung das Vertrauen. Besitzer dieser Geräte sollten ihre Logs prüfen und die Firmware aktualisieren.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
