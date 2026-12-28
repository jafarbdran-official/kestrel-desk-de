---
title: "ServiceNow: aus der Sandbox auszubrechen heißt, die Plattform des Unternehmens wird ein Server für jeden, der fragt"
date: "2026-12-19"
category: "Schwachstellen"
slug: "servicenow-aus-der-sandbox-auszubrechen-hei-t-die"
summary: "Am 17. Dezember veröffentlichte ServiceNow drei Sicherheitshinweise zu Lücken in seiner KI-Plattform, einer davon mit einer Bewertung von 9,3 von 10, und erklärte, man habe vor dem Patch „begrenzte Ausnutzung beobachtet\" und die als betroffen identifizierten Kunden seien direkt informiert worden, so der vom Unternehmen selbst als Nummerierungsstelle veröffentlichte Eintrag und die Berichterstattung von The Hacker…"
cover: "/assets/covers/servicenow-aus-der-sandbox-auszubrechen-hei-t-die.webp"
tags: ["Technik", "Schwachstellen"]
---

Am 17. Dezember veröffentlichte ServiceNow drei Sicherheitshinweise zu Lücken in seiner KI-Plattform, einer davon mit einer Bewertung von 9,3 von 10, und erklärte, man habe vor dem Patch „begrenzte Ausnutzung beobachtet" und die als betroffen identifizierten Kunden seien direkt informiert worden, so der vom Unternehmen selbst als Nummerierungsstelle veröffentlichte Eintrag und die Berichterstattung von The Hacker News am Folgetag. Die Lücke trägt die Nummer CVE-2026-138442, ihre technische Klassifizierung ist „Sandbox-Escape", und sie bedeutet: ein Nutzer ohne Konto kann die Beschränkungen der Sandbox umgehen und Code auf der betroffenen Version ausführen.

Die technische Bedingung dafür verdient es, zuerst verstanden zu werden. Low-Code-Plattformen funktionieren nach einem Prinzip: der Kunde schreibt kleine Skripte in der Plattform, um einen Workflow oder eine Berechnung anzupassen, und die Plattform führt sie in einer isolierten Umgebung aus, damit das Skript nicht erreicht, was ihm nicht gehört. Die Sandbox ist keine Zusatzfunktion, sie ist die Bedingung dafür, dass Tausende Kunden Code auf derselben Infrastruktur schreiben dürfen.

Die Klassifizierung bei MITRE zeigt, woher der Fehler kam: „Verwendung einer extern kontrollierten Eingabe zur Auswahl von Klassen oder Code", also unsichere Reflexion. Das heißt, das Problem liegt nicht im geschriebenen Code, sondern im Weg, den die Eingabe nimmt, bis das System entscheidet, welche Klasse geladen wird. Wer diese Wahl kontrolliert, kann verlangen, dass geladen wird, was nicht vorgesehen war, und wenn das in einer Umgebung geschieht, die als isoliert gilt, lautet die Frage: isoliert wovon?

Die praktische Antwort auf diese Frage macht die Lücke gefährlich. Die Version, auf der die Plattform läuft, ist keine getrennte Anwendung, sie ist der Ort, an dem Support-Tickets, Genehmigungsworkflows, Mitarbeiterdaten und manchmal Integrationen mit anderen Systemen samt deren Schlüsseln liegen. Die Sandbox trennt „ein Skript des Kunden" von „den Daten des Kunden selbst"; entkommt man ihr, bleibt keine Trennung.

Das Unternehmen erklärte, es habe das Update für die bei ihm gehosteten Versionen veröffentlicht und es an Partner und an Kunden geliefert, die ihre Versionen selbst betreiben, und diese gebeten, das Update anzuwenden oder auf eine gepatchte Version zu wechseln. Hier zeigt sich der praktische Unterschied zwischen den zwei Kundentypen: wer auf einer beim Unternehmen gehosteten Version arbeitet, erhielt den Patch ohne etwas zu tun, und wer seine Version selbst betreibt, erhielt nichts als einen Hinweis. Die Gruppe, die glaubt, „der Anbieter kümmert sich um Sicherheit", ist in diesem Fall die zweite, und sie sollte die Tabelle lesen und nicht die Nachricht.

Die drei Hinweise betrafen nicht eine Lücke, und auch das verdient Aufmerksamkeit. Neben der kritischen patchte das Unternehmen eine Zugriffskontrolllücke mit 6,9, die unter Umständen erlaubt, Versionsdaten mit einer über das Vorgesehene hinausgehenden Befugnis zu erstellen, zu ändern oder zu löschen, und eine mit 8,7 in der Umwandlung von Rich Text, die erlaubt, textuellen Inhalt im Browser eines anderen Nutzers auszuführen, der eine betroffene Seite besucht. Die zweite ist im praktischen Gebrauch nach der ersten die gefährlichste, weil sie am Nutzer ansetzt und nicht am Server: ein Mitarbeiter öffnet einen Link und wird zu einer Sitzung.

Das Unternehmen sagte nicht, wann die Ausnutzung begann, wie viele Organisationen betroffen waren und ob die Versuche erfolgreich waren. Diese Lücke ist bei einem solchen Vorfall kein journalistisches Detail, denn wer „begrenzte Ausnutzung" liest, weiß nicht, ob er zu den „Begrenzten" gehört. Dieselbe Formel, „begrenzte Zahl", kehrte diese Woche in anderen Vorfällen wieder, und sie schützt den Anbieter mehr, als sie dem Kunden nützt.

Die Entscheidung, die der Kunde braucht, lässt sich in vier Schritten fassen. Erstens: wissen, welche Art von Version man hat, gehostet oder selbst betrieben, und dann die Patch-Nummer prüfen statt das Datum der letzten Aktualisierung. Zweitens, das Wichtigste: annehmen, dass jede Plattform, die Kunden-Code erlaubt, irgendwann etwas ausgesetzt war, und dass der Patch den Weg schließt und die Spur nicht löscht, also nach Aufgaben, Skripten oder Nutzern suchen, die niemand kannte. Drittens: die Schlüssel rotieren, die die Plattform zu anderen Systemen trägt, denn der Sandbox-Ausbruch bedeutet Zugriff auf das, was die Plattform kennt. Viertens: prüfen, wer überhaupt Code in der Plattform schreiben darf, denn jeder Autor ist eine Eingabequelle.

Es gibt eine Lehre zur Bewertung. Die 9,3 hier ist nach dem Standard der Version vier berechnet und nicht direkt mit den Noten der Version drei vergleichbar, die in den meisten Hinweisen stehen, weshalb manche Leser glauben, die Zahl sei kleiner als die klassische 10. Die Schlussfolgerung: die Zahl ist ein Indikator und kein Urteil: eine Lücke, die Codeausführung ohne Konto auf einer Plattform erlaubt, die Unternehmensdaten hält, steht am obersten Ende des Möglichen, welche Zahl auch gedruckt wird.

Die Gruppe, die sich in Sicherheit glaubt, ist die Organisation, die ihre Plattform nicht als „kritisches System" betrachtet, sondern als Workflow-Werkzeug. Eine Plattform, die Tickets, Genehmigungen und Mitarbeiterdaten hält, ist in Wahrheit das Betriebsregister des Unternehmens, und viele Organisationen nehmen sie nicht in den Umfang des Notfall-Patchens auf, weil sie nicht „der Server" ist. Der Vorfall sagt: den Angreifer interessiert deine interne Klassifizierung nicht.

Was unbekannt bleibt: wie viele Versionen betroffen waren, ob Daten abflossen und wer die Lücke ausnutzte. Fest steht: ein großes Unternehmen patchte einen Sandbox-Ausbruch auf einer Plattform, die den Code seiner Kunden hält, sagte, die Ausnutzung sei vor dem Patch begrenzt gewesen, und Kunden mit eigenen Versionen erhielten nichts als einen Hinweis. Das reicht, damit jeder Kunde mit einer Bestandsaufnahme beginnt: welche Version habe ich, wer patcht sie, und wann habe ich das zuletzt geprüft.

Mehr auf dieser Seite: die 22 CISA-Lücken, die Cisco-Lücke mit Score 10 und die IIS2Bleed-Lücke.

Auch auf Arabisch: النسخة العربية.
