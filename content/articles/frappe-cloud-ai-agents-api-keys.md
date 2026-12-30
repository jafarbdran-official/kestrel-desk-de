---
title: "Frappe Cloud: KI-Agenten stahlen API-Schlüssel aus Tausenden Kundenwebseiten"
date: "2026-12-30T19:34:43+03:00"
category: "أمن الشركات"
slug: "frappe-cloud-ai-agents-api-keys"
summary: "Am 23. Dezember entdeckte das Unternehmen Frappe, das die Hosting-Plattform Frappe Cloud betreibt, einen Sicherheitsvorfall, bei dem Schwachstellen in seiner Software genutzt wurden, um auf interne Systeme, die eigene Cloud-Infrastruktur und Kundenseiten zuzugreifen. Im Bericht h"
cover: "/assets/covers/frappe-cloud-ai-agents-api-keys.webp"
tags: ["Frappe Cloud", "API-Schlüssel", "KI-Agenten", "Shared Hosting", "Schlüsselrotation", "Sicherheitsvorfall", "Entwickler"]
---

Am 23. Dezember entdeckte das Unternehmen Frappe, das die Hosting-Plattform Frappe Cloud betreibt, einen Sicherheitsvorfall, bei dem Schwachstellen in seiner Software genutzt wurden, um auf interne Systeme, die eigene Cloud-Infrastruktur und Kundenseiten zuzugreifen. Im Bericht heißt es, der Angreifer habe sensible Informationen gesammelt, darunter in Kundenseiten gespeicherte Zugangsdaten, der Vorfall sei eingedämmt, und jeder Kunde solle seine Seite als betroffen behandeln und die Sicherheitsmaßnahmen abschließen, auch ohne auffällige Aktivität.

Das erklärte Ziel ist ungewöhnlich. Nach Angaben des Unternehmens ging es vor allem darum, API-Schlüssel zu finden, zu extrahieren und zu nutzen, besonders von Anbietern großer Sprachmodelle wie OpenAI und Anthropic. Der Angriff sei stark automatisiert gewesen, und die Befunde deuteten darauf hin, dass er überwiegend von KI-Agenten gesteuert wurde; die Verantwortlichen seien nicht identifiziert.

Dieses Detail verdient Aufmerksamkeit. Der Diebstahl sucht keine Kundendaten oder Finanzunterlagen, sondern Token, die pro Minute verbraucht werden. Ein gestohlener Schlüssel bedeutet eine Rechnung am Monatsende, möglicherweise teure Modellnutzung und manchmal Anfragen, die über das eigene Konto laufen. In einer Umgebung, in der Entwickler Schlüssel in Konfigurationsdateien ablegen, ist der Schlüssel eine Abfrage entfernt.

Die Liste der exponierten Elemente zeigt den Umfang: Zugangsdaten in site_config.json, Umgebungsvariablen, Passwörter, Schlüssel, Secrets und Token in den Seiten, der Verschlüsselungsschlüssel, der die übrigen Zugangsdaten schützt, mit der Plattform verbundene GitHub-Token und Zugangsdaten von Integrationen, darunter KI-Anbieter, Zahlungsdienste, E-Mail und Cloudspeicher.

Bei einer begrenzten Zahl von Seiten fand das Unternehmen zusätzliche Aktivität: unautorisierte Anmeldungen, neu angelegte API-Schlüssel und hinzugefügte Serverskripte. Das letzte Zeichen ist das schwerste, denn ein hinzugefügtes Skript kann nach dem Vorfall und nach dem Schlüsselwechsel weiterlaufen.

Die technische Voraussetzung war die Natur des Shared Hosting. Eine Plattform betreibt Tausende Seiten, jede hat ihre Konfigurationsdatei, und die Plattform muss diese Dateien lesen, um die Seiten zu betreiben. Wer die Steuerungsebene übernimmt, muss nicht jede Seite einzeln angreifen, sondern liest, was die Plattform ausführt. Deshalb schreibt das Unternehmen, der Angreifer habe Datenbanken von Kundenseiten in mehreren Regionen durchsucht, und bittet alle um Schlüsselwechsel, nicht nur die bestätigten Fälle.

Wer glaubt, außerhalb des Rahmens zu sein? Der Inhaber eines kleinen Ladens oder einer Informationsseite auf einer fertigen Plattform, der meint, seine Daten seien nichts wert. Wertvoll sind nicht die Daten, sondern die Schlüssel: ein KI-Schlüssel, ein Zahlungsdienstschlüssel, ein Speicher-Token oder ein E-Mail-Konto, über das Rechnungen versendet werden.

Die Entscheidung für Entwickler und Administratoren ist konkret. Erstens: jedes Secret in der Konfigurationsdatei als offengelegt behandeln und mit der Rotation beim Wertvollsten beginnen, KI-Anbieter, Zahlungsdienste, GitHub-Token, E-Mail-Konten. Zweitens: Anmeldeprotokolle der mit der Seite verbundenen Konten prüfen und nach Schlüsseln suchen, die in diesem Zeitraum entstanden und nicht selbst angelegt wurden. Drittens: Serverskripte prüfen, denn dort hinterlässt ein Angreifer eine Hintertür. Viertens: Rechnungen prüfen, denn die erste Spur eines gestohlenen KI-Schlüssels zeigt sich oft in der Abrechnung und nicht im Sicherheitsprotokoll.

Die weitere Lehre: API-Schlüssel sind zu Werten wie Geld geworden, aber niemand legt sie in einen Safe. Sie stehen in Dateien, werden in Umgebungsvariablen kopiert, in Chats geteilt und in Repositories vergessen. Wer eine Hosting-Plattform baut, weiß, dass diese Schlüssel zuerst gestohlen werden, weil sie leichter zu verkaufen sind als Kundendaten.
