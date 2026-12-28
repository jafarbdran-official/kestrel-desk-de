---
title: "Singapur: 1,1 Millionen Datensätze gingen über eine Umfrage-App hinaus, entdeckt wurden sie vier Monate später"
date: "2026-12-24"
category: "Technik"
slug: "singapur-11-millionen-datensatze-gingen"
summary: "NHG Health und Synapxe, die Agentur für die IT des öffentlichen Gesundheitswesens in Singapur, teilten in einer gemeinsamen Erklärung am Donnerstag, 24. Dezember 2026, mit, dass über das Kundenbeziehungssystem der Gruppe unautorisiert auf die personenbezogenen Daten von rund 1,1 Millionen Menschen zugegriffen wurde."
cover: "/assets/covers/singapur-11-millionen-datensatze-gingen.webp"
tags: ["Technik"]
---

Erreichbar waren Namen, Kontaktdaten, nationale Identitätsnummern, Alter und Verwaltungscodes, die chronische Erkrankungen anzeigen. Patientenakten, Kartendaten und Bankinformationen liegen in getrennten Systemen und waren nicht betroffen, hieß es.

Entdeckt wurde der Vorfall nicht im Gesundheitssystem selbst, sondern durch die Beobachtung von Mustern. Am 22. Dezember fiel bei einer routinemäßigen Bedrohungsprüfung ungewöhnlicher Zugriff auf, und die Analyse historischer Protokolle zeigte verdächtige Aktivität bis zurück in August und September, mit ersten Hinweisen auf unautorisierten Zugriff bei drei Gelegenheiten in diesen zwei Monaten.

Der Einstieg war kein Portal für Patientenakten, sondern eine internetzugewandte Umfrage-App für Kundenzufriedenheit, die am System hängt. Gesundheitsminister Ong Ye Kung sagte, der Zugriff sei über diese App erfolgt; sie ging im Juni in Betrieb, und seit einem routinemäßigen Sicherheitsupdate im Oktober waren keine Einbrüche festgestellt worden.

Die Schwachstelle lag in einem Dienstleisterdienst für die Zufriedenheitsumfragen. Der Minister nannte unter den Beteiligten NTT, Avanade, Microsoft, Sitecore und Vercel. Diese Streuung ist Teil des Problems: Je mehr Parteien eine Anwendung berühren, desto langsamer lässt sich klären, wem die ausgenutzte Lücke gehört.

In einem technischen Detail, das den Abstand zwischen Aktivität und Entdeckung erklärt, erklärte die Erklärung, der Zugriff habe einen missbrauchten Sitzungsschlüssel genutzt, was autorisierten von unautorisiertem Zugriff schwer unterscheidbar macht. Für die Überwachung wirkte die Sitzung legitim, weil sie es war; der Unterschied war, wer dahinterstand.

Das betroffene System liegt in einer externen Cloud und ist physisch von kritischen klinischen Systemen und Patientenakten getrennt, weshalb die Akten außen vor blieben. Physische Trennung schützt nicht, was die Verwaltungsschicht sammelt: Name, Identitätsnummer, Alter und ein Code für eine chronische Krankheit reichen zusammen für eine überzeugende Phishing-Nachricht oder einen Identitätsmissbrauch.

Der Minister sagte, es gebe bislang keinen Hinweis darauf, dass Daten verändert, beschädigt, heruntergeladen oder exfiltriert wurden, es habe keine Lösegeldforderung gegeben, und der Vorfall wirke wie ein weiterer opportunistischer Angriff mit KI-Werkzeugen. Erste Prüfungen zeigten keine ähnlichen Einbrüche bei SingHealth oder NUHS.

Der Vorfall wurde der Cyber Security Agency und der Datenschutzkommission gemeldet, eine Anzeige bei der Polizei erstattet, das betroffene Konto deaktiviert und die Umfrage-App offline genommen. Einen Tag zuvor hatte Singapur die nationale Warnstufe für Cyberbedrohungen angesichts einer Zunahme von Vorfällen auf einen erhöhten Alarmzustand angehoben.

Der Fall zeigt nicht die Schwäche eines Krankenhauses, sondern dass die Schicht, die Patientendaten für Verwaltung und Zufriedenheitsumfragen sammelt, am wenigsten geschützt und am meisten kumulativ ist. Die Akte steht hinter einer Mauer, die Umfrage-App schaut ins Internet, und dieselben Daten treffen sich in der Mitte. Wer die vier Monate zwischen August und dem 22. Dezember verantwortet, ist noch nicht beantwortet.
