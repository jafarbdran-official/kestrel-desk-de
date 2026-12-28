---
title: "Mixpanel legt neue Datenpanne durch eine Schwachstelle in Open-Source-Software eines Drittanbieters offen"
date: "2026-12-06"
category: "Technik"
slug: "mixpanel-legt-neue-datenpanne-durch"
summary: "Die Analyseplattform Mixpanel hat einen neuen Sicherheitsvorfall offengelegt, bei dem Angreifer eine Schwachstelle in Open-Source-Software eines Drittanbieters ausnutzten, um unbefugten Zugang zu ihren Systemen zu erlangen, so BleepingComputer. In einer Sicherheitsmitteilung am Freitag sagte das Unternehmen, der Vorfall habe Anfang dieser Woche begonnen und einen Teil der Kunden betroffen."
cover: "/assets/covers/mixpanel-legt-neue-datenpanne-durch.webp"
tags: ["Technik"]
---

### Was das Unternehmen tat

Mixpanel schloss die Schwachstelle, blockierte die Angreifer, meldete alle Nutzer ab und wechselte vorsorglich interne Zugangsdaten. Es deaktivierte außerdem die Authentifizierung per Projekt-API-Secret für seine Export- und Abfrage-APIs, die jetzt nur noch Dienstkonten akzeptieren, widerrief den Zugriff von über OAuth verbundenen Drittanbieter-Apps und löschte zwischengespeicherte Inhalte.

### Was nicht bekannt ist

Das Unternehmen hat weder die Schwachstelle noch die Zahl der betroffenen Kunden oder die offengelegten Daten genannt und lehnte es ab, Fragen von BleepingComputer zu beantworten. Es sagt, es habe die betroffenen Kunden direkt benachrichtigt und sie vor Phishing-E-Mails gewarnt, die nach Zugangsdaten oder Zahlungen fragen.

Der Vorfall kommt knapp über ein Jahr nach einer früheren Panne im November 2025, die auf einen SMS-Phishing-Angriff folgte und Unternehmen wie OpenAI und CoinTracker betraf.

Meine Meinung: Kunden der Plattform sollten ihre API-Schlüssel und Integrationsgeheimnisse wechseln und die über OAuth verbundenen Apps prüfen, auch ohne direkte Benachrichtigung.

Maschinelle Übersetzung aus dem arabischen Original; nicht von einem menschlichen Redakteur geprüft. Die arabische Ausgabe ist die Referenzversion.
