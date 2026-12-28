---
title: "Microsoft veröffentlicht einen Notfallpatch für eine neue, aktiv ausgenutzte IIS-Schwachstelle, zwei Tage nach dem monatlichen Update"
date: "2026-12-13"
category: "Schwachstellen"
slug: "microsoft-veroffentlicht-einen-notfallpatch-fur-eine"
summary: "Microsoft hat außerhalb seines monatlichen Patch-Zyklus Notfall-Sicherheitsupdates veröffentlicht, um eine neue kritische Schwachstelle in Internet Information Services (IIS) zu beheben, der Webserver-Software, mit der Windows und Windows Server Websites, Anwendungen und Dienste hosten."
cover: "/assets/covers/microsoft-veroffentlicht-einen-notfallpatch-fur-eine.webp"
tags: ["Technik", "Schwachstellen"]
---

Microsoft hat außerhalb seines monatlichen Patch-Zyklus Notfall-Sicherheitsupdates veröffentlicht, um eine neue kritische Schwachstelle in Internet Information Services (IIS) zu beheben, der Webserver-Software, mit der Windows und Windows Server Websites, Anwendungen und Dienste hosten. Die Schwachstelle wird als CVE-2026-105519 geführt; das Unternehmen erklärt, es sei „sich einer aktiven Ausnutzung bewusst", und stuft sie als kritisch ein.

Je nach Konfiguration könnte ein Angreifer Zugriffsbeschränkungen umgehen, sensible Informationen und geschützte Funktionen erreichen, Dienstverweigerungszustände verursachen oder Code aus der Ferne ausführen. Diese Liste ist der Unterschied zwischen einer Schwachstelle, die Informationen preisgibt, und einer, die einen ganzen Server öffnet. Das Microsoft Security Response Center erklärte in einem Beitrag auf X, das Unternehmen „stuft diese Schwachstelle als kritisch ein, und uns ist eine aktive Ausnutzung bekannt", und empfahl dringend, das Update zügig zu installieren, beginnend mit internetexponierten IIS-Servern und Systemen, die sensible oder geschäftskritische Anwendungen hosten.

Der wichtigste Teil dieses Vorfalls ist seine Herkunft. Ein Microsoft-Sprecher sagte, die Schwachstelle sei „im Rahmen unserer Untersuchung von CVE-2026-142748" identifiziert worden, der als NemesIIS bekannten Schwachstelle, die am 8. Dezember im monatlichen Update gepatcht wurde. Der Sprecher ergänzte: „Wir haben eine separate Schwachstelle identifiziert, die Internet Information Services (IIS) betrifft. Wir haben Entwicklung und Veröffentlichung eines außerplanmäßigen Sicherheitsupdates beschleunigt, um dieses Problem zu adressieren und Kunden zu schützen." Die beiden Schwachstellen sind nicht dieselbe, liegen aber am selben Ort: der ASP.NET-Schicht über IIS, die Benutzerauthentifizierung und Zugriffsbeschränkungen verwaltet.

Microsoft hat nicht offengelegt, wann die Ausnutzung erstmals erkannt wurde, wer dahintersteht und wo die Schwachstelle zuvor öffentlich bekannt wurde. Die erste Anleitung zum Notfallupdate listete zudem Erkennungen des Virenschutzes Microsoft Defender im Zusammenhang mit NemesIIS, was Fragen dazu aufwirft, wie eng die beiden Schwachstellen zusammenhängen; diese Fragen sind öffentlich noch nicht geklärt.

Es gibt einen institutionellen Kontext, der Systemadministratoren hilft. Die US-Behörde für Cybersicherheit und Infrastruktursicherheit nahm die frühere Schwachstelle CVE-2026-142748 am 9. Dezember in ihren Katalog bekannter ausgenutzter Schwachstellen auf und gab eine dringende Anweisung heraus, die am 8. Dezember veröffentlichten .NET-Framework-Updates zu installieren und betroffene Systeme neu zu starten, mit Priorität auf internetexponierten IIS-Servern. Wer nicht sofort patchen kann, sollte den Zugriff auf diese Server mit Regeln einer Web-Application-Firewall beschränken, mit dem ausdrücklichen Hinweis, dass solche Regeln eine vorübergehende Ersatzkontrolle sind und das Patchen nicht ersetzen. Der wichtigste Teil dieser Anleitung kommt nach der Installation: ASP.NET-Maschinenschlüssel rotieren und dann IIS oder den Host neu starten, denn die Schwachstelle betrifft die zugrunde liegende ASP.NET-Kompilierungspipeline, berührt also jede abhängige Drittanbieter-Anwendung oder jedes Framework.

In der Praxis ist die Priorität klar: Wer einen IIS-Server mit einer Anwendung betreibt, die Formularauthentifizierung und konfigurationsbasierte Zugriffsregeln nutzt, sollte das Notfallupdate vor Wochenende installieren und davon ausgehen, dass der Server ausgenutzt wurde, wenn er internetexponiert und ungepatcht war. Diese Annahme ist kein Pessimismus, sondern eine billige Vorsicht: Schlüssel rotieren, kürzlich angelegte Konten prüfen und geänderte Dateien in den Anwendungspfaden kontrollieren.

Aufmerksamkeit verdient die Abfolge selbst: ein monatlicher Patch am 8. Dezember, dann eine zweite Schwachstelle, die bei der Untersuchung der ersten gefunden wurde, dann ein Notfallupdate am 10. Dezember. Diese Abfolge erklärt, warum regelmäßiges Patchen allein nicht reicht und warum jedes technische Team einen Schnellreaktionsplan braucht statt nur einen Patch-Kalender. Ein Gegner wartet nicht auf den zweiten Dienstag des Monats.

Wer kein technisches Team hat, sollte seinen Hosting-Anbieter drei Dinge fragen: Läuft mein Server unter IIS, wurde das Update vom 10. Dezember installiert, und nutzt die Anwendung Formularauthentifizierung und konfigurationsbasierte Zugriffsregeln?

Im weiteren Sinn entsteht der größte Schaden in diesen Fällen durch verzögertes Patchen bei kleinen und mittleren Organisationen, die annehmen, ihre Server seien weniger wert. Eine Schwachstelle unterscheidet nicht zwischen der Website eines großen Unternehmens und der einer Praxis, und der wirkliche Unterschied ist, dass die erste ein Team hat, das Warnungen liest, während die zweite es erfährt, wenn ihre Seite nicht mehr funktioniert.

Automatische Übersetzung des Originals; nicht von einem menschlichen Redakteur gegengelesen. Die arabische Ausgabe ist die maßgebliche Fassung.
