---
title: "Die IIS2Bleed-Lücke: Ein Speicherlesen wirkt harmlos, bis ein Verschlüsselungsschlüssel darin auftaucht"
date: "2026-12-18"
category: "Schwachstellen"
slug: "die-iis2bleed-lucke-ein-speicherlesen-wirkt-harmlos"
summary: "Am 16. Dezember aktualisierte Microsoft seinen Hinweis zu einer Lücke im HTTP.sys-Treiber im Windows-Kernel mit der Aussage, es gebe „verlässliche Hinweise“ auf Ausnutzung zu diesem Datum. Die Lücke läuft als CVE-2026-145705 und heißt IIS2Bleed, hat einen Score von 7,5 und war im Dezember-Patch-Tuesday-Release behoben, so SecurityWeek."
cover: "/assets/covers/die-iis2bleed-lucke-ein-speicherlesen-wirkt-harmlos.webp"
tags: ["Technik", "Schwachstellen"]
---

Am 16. Dezember aktualisierte Microsoft seinen Hinweis zu einer Lücke im HTTP.sys-Treiber im Windows-Kernel mit der Aussage, es gebe „verlässliche Hinweise“ auf Ausnutzung zu diesem Datum. Die Lücke läuft als CVE-2026-145705 und heißt IIS2Bleed, hat einen Score von 7,5 und war im Dezember-Patch-Tuesday-Release behoben, so SecurityWeek. Die Seite meldete auch, die US-Cybersicherheitsbehörde CISA habe sie in ihren Katalog bekannter ausgenutzter Schwachstellen aufgenommen und Bundesbehörden verpflichtet, bis 19. Dezember zu patchen.

Technisch ist die Lücke ein Out-of-Bounds-Read: Der Angreifer liest Speicher, der nicht seiner ist, remote und ohne Authentifizierung, aus einem Prozess mit höheren Rechten als seinen. Diese Klasse hat einen irreführenden Ruf. Sie wird als „Informationsleck“ gelesen und deshalb ans Ende der Prioritätenliste gesetzt, obwohl sie in Wahrheit der Diebstahl von Geheimnissen ist. Was der Angreifer liest, ist kein durchlaufender Text, sondern der Speicherinhalt eines Servers, auf dem eine Webanwendung läuft.

Forscher von HWG Sababa und Equixly, Pietro Foroni, Daniele Farronato und Alessio Dalla Piazza, sagten, die Lücke erlaube das Abfließen von machineKeys, dem Schlüssel, mit dem IIS den Sitzungszustand signiert, zusammen mit Datenbank-Verbindungszeichenfolgen, zwischengespeicherten Dateien und Seiteninhalten anderer Nutzer. Am 8. Dezember veröffentlichten sie technische Details und eine funktionierende Ausnutzung, so SecurityWeek.

Der Satz, der die Lücke von „moderat“ zu „schwer“ hebt, ist dieser: Der abgeflossene Schlüssel ist der, der das Zustandsobjekt schützt, das ASP.NET bei jeder Anfrage deserialisiert. Wer den Schlüssel hat, kann korrekt signierten Zustand bauen, und wer das kann, kann den Server dazu bringen, Daten eigener Wahl zu deserialisieren — ein Weg, der in remote Codeausführung endet. Eine als Speicherlesen gelesene Lücke wird zum ersten Glied einer Kette, die in voller Serverkontrolle endet.

Die unmittelbare technische Ursache ist präziser als das Wort „Bug“. Laut Forscherbeschreibung gibt es einen veralteten Range-Zähler in HTTP.sys: Nach dem Verwerfen eines nicht erfüllbaren Bereichs nutzt der Treiber weiter den ursprünglichen Zähler für die Antwort, sodass der überzählige Teil der Antwort über den Dateipuffer hinaus in angrenzenden Speicher reicht. Der Fehler liegt in der Buchführung, nicht in der Identitätsprüfung, deshalb schützt weder Passwort noch Firewall.

Betroffen sind nicht alle IIS-Server, sondern Anwendungen, die HTTP.sys für HTTP/2- oder HTTP/3-Verkehr mit Range-Verarbeitung nutzen, also Anfragen nach einem Teil einer Datei. Genau diese Funktion brauchen Medien-, Datei- und Berichtsseiten, und sie sind oft offene Endpunkte ohne Benutzerkonto, weil ihre Aufgabe ist, jedem Besucher eine Datei zu geben. Wer glaubt, sein Server sei außer Gefahr, weil er IIS nicht der Welt aussetzt, sollte eine Frage stellen: Liefert er Dateien per Range über HTTP/2?

Die Lücke hat einen Kontext, der sie gefährlicher macht, als sie aussieht. Sie erschien in den Nachrichten neben zwei weiteren: CVE-2026-142748 im .NET Framework, bekannt als NemesIIS, und CVE-2026-105519 in IIS, als Zero-Day ausgenutzt. ConnectWise sagte, Angreifer hätten am 11. Dezember begonnen, exponierte Server zu scannen, und Health-ISAC veröffentlichte am selben Tag einen Bericht, der „einen Mitgliedsbericht über aktive Ausnutzung“ der Lücke erwähnt. Laut der deutschen Seite heise verbreitet sich bereits ein Wurm über NemesIIS.

Diese Zeitleiste heißt: Das Expositionsfenster öffnete nicht am Tag des Patches, sondern am Tag der Veröffentlichung des funktionierenden Exploits, dem 8. Dezember. Wer am Patch Tuesday patchte, war vor der folgenden Ausnutzung geschützt; wer nach dem 16. Dezember patchte, ließ die Tür mindestens acht Tage für ein veröffentlichtes Werkzeug offen und für Scanning, das am 11. begann.

Die Entscheidung eines Systemadministrators endet nicht beim Patchen. Der erste Schritt ist sofortiges Patchen, Bundesbehörden müssen es bis zum 19. tun. Der zweite Schritt zählt mehr: Behandle jedes Geheimnis, das durch den Speicher dieses Servers lief, als exponiert, beginnend mit den machineKeys. Das Rotieren des machineKey macht jeden bestehenden Sitzungszustand ungültig, eine lästige Maßnahme, weil sie Nutzer ausloggt, weshalb sie meist verschoben wird — und genau darauf verlässt sich ein Angreifer.

Der dritte Schritt ist die Suche in den Protokollen nach der Kette: Anfragen mit seltsamen oder überlappenden Range-Headern, dann spätere Anfragen mit korrekt signiertem Zustand, den die Anwendung nicht erzeugt hat, dann ungewöhnliche Aktivität des Webdienst-Prozesses. Der vierte ist, den Zugriff des Servers auf vertrauenswürdige Netze zu begrenzen, wo möglich, denn die Lücke wird remote ohne Konto ausgenutzt.

Für alle, die nicht sofort patchen können, nennt SecurityWeek als Alternative, HTTP/2 und HTTP/3 in HTTP.sys zu deaktivieren, mit ausdrücklicher Warnung: Anwendungen, die diese Protokolle brauchen, funktionieren dann nicht mehr. Das ist eine echte Ingenieursentscheidung und kein Zaubermittel, weil sie Exposition gegen Ausfall tauscht, und die Entscheidung gehört dem, der weiß, welcher Dienst über welches Protokoll läuft.

Die Bewertung verdient eine Pause. Eine 7,5 gilt als „hoch“, nicht „kritisch“, doch CISA listete sie und verlangte Patchen binnen zwei Tagen. Der Grund: Der Score misst den Einschlag der Lücke selbst, nicht ihren Einschlag innerhalb einer Kette. Eine Lücke, die einen Schlüssel übergibt, öffnet andere Türen, und ihre Wirkung misst sich nicht daran, was sie tut, sondern daran, was andere ihretwegen tun. Das ist eine grundsätzliche Schwäche von Bewertungssystemen, die gelesen werden, als wären sie Entscheidungen.

Was unbekannt bleibt, sollte gesagt werden: wie viele Server tatsächlich ausgenutzt wurden, ob der gestohlene Schlüssel vor dem Patchen zur Codeausführung genutzt wurde und wer hinter der Ausnutzung steht. Microsoft hat keine detaillierten Indikatoren veröffentlicht, und CISA sagte nichts zur Identität der Angreifer. Gesichert ist, dass eine Leselücke im Kernel eines Webdienstes ein Weg zur Codeausführung wurde, und dass der Patch den Weg schloss, ohne die Möglichkeit zu schließen, dass ihn jemand schon gegangen ist.

Mehr auf dieser Website: ZTE kehrt nach Syrien zurück, Googles erweiterter Schutz und quantenresistente Verschlüsselung.

Auch auf Arabisch: النسخة العربية · und auf Englisch: English version.
