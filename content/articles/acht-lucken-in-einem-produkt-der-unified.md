---
title: "Acht Lücken in einem Produkt: der Unified-Communications-Server wurde zu einem methodischen Arbeitsfeld"
date: "2026-12-19"
category: "Schwachstellen"
slug: "acht-lucken-in-einem-produkt-der-unified"
summary: "Am 18. Dezember nahm die US-Cybersicherheitsbehörde CISA zehn Lücken in ihren Katalog tatsächlich ausgenutzter Schwachstellen auf, acht davon in einem einzigen Produkt: MiCollab von Mitel, dem Unified-Communications-Server, der Voicemail, Konferenzen, Verzeichnis und Integration mit anderen Systemen bietet, so die am selben Tag veröffentlichte Ankündigung."
cover: "/assets/covers/acht-lucken-in-einem-produkt-der-unified.webp"
tags: ["Technik", "Schwachstellen"]
---

Am 18. Dezember nahm die US-Cybersicherheitsbehörde CISA zehn Lücken in ihren Katalog tatsächlich ausgenutzter Schwachstellen auf, acht davon in einem einzigen Produkt: MiCollab von Mitel, dem Unified-Communications-Server, der Voicemail, Konferenzen, Verzeichnis und Integration mit anderen Systemen bietet, so die am selben Tag veröffentlichte Ankündigung. Die zwei übrigen betreffen das Backup-Plugin von Acronis für die cPanel-Umgebung.

Die Verteilung selbst ist die Nachricht. Die acht sind keine ähnlichen Lücken an einer Stelle, sondern über vier Komponenten verteilt: den Konferenzdienst für Audio, Web und Video, die einheitliche Voicemail, den MiCollab-Clientdienst und die virtuelle MiVoice-Version. Werden acht Lücken eines Produkts in einer Charge aufgenommen, ist die vernünftige Schlussfolgerung nicht, das Produkt sei zwingend schlecht, sondern jemand arbeitet daran mit Methode: eine Komponente öffnen, eine Lücke finden, zur nächsten gehen.

Die Lücke, bei der man innehalten sollte, ist nicht die wiederholte Befehlsinjektion, sondern „im Code fest verdrahtete Zugangsdaten". Laut der CISA-Beschreibung, die eine spätere Zusammenfassung wiedergibt, trägt der Konferenzdienst ein Dienstkonto, das im Produkt selbst eingebettet ist, was einem Angreifer ohne Authentifizierung Zugriff auf die Konferenzfunktionen erlaubt, Konferenzen zu erstellen und zu planen und auf deren Metadaten zuzugreifen. Das heißt: Patchen kann unzureichend sein: fest verdrahtete Daten stecken in jeder Kopie des Produkts, wer sie einmal kannte, kennt sie in jeder Kopie, in der sie nicht geändert wurden.

Der Unterschied zwischen „patchen" und „verwalten" zeigt sich hier am deutlichsten. Befehlsinjektion wird durch ein Update geschlossen, fest verdrahtete Zugangsdaten werden durch Update, Rotation und Widerruf geschlossen, und die Rotation kann unzureichend sein, wenn das Konto selbst im Produkt eingebettet ist. Deshalb kann eine Organisation, die am Tag der Ankündigung patchte, gegen die neue Ausnutzung sicher sein und nicht gegen das Konto, das der Angreifer vor einem Jahr kannte.

Eine weitere Lücke verdient Erwähnung, weil sie einen Designzustand beschreibt und keinen Programmierfehler: „Initialisierung einer Ressource mit unsicherem Standardwert" im Konferenzdienst, die einem Angreifer ohne Authentifizierung erlaubt, vorbereiteten schädlichen Inhalt auszuführen. Das Produkt akzeptiert mit seiner Standardkonfiguration etwas, das es hätte ablehnen müssen. Und die Standardkonfiguration nutzen die meisten Kunden, weil sie nicht wissen, dass es eine andere gibt.

Die Fristen der Behörde zeigen die Risikoreihenfolge: Bundesbehörden müssen die Mitel-Lücken bis zum 21. Dezember schließen, drei Tage nach der Ankündigung, und die zwei Acronis-Lücken bis zum 1. Januar. Der Unterschied zwischen solchen Fristen ist nicht willkürlich: die erste gilt für Lücken, die aus der Ferne und ohne Konto auf einem Gerät an der Grenze ausnutzbar sind, die zweite für Lücken, die meist lokale Berechtigung brauchen.

Die Gruppe, die glaubt, weit weg zu sein, ist die Organisation, die den Kommunikationsserver als „Telefonsystem" und nicht als „Datensystem" betrachtet. Ein solches Produkt trägt Anrufprotokolle, Voicemail, Mitarbeiterverzeichnisse und manchmal Integrationen mit der Gebäudezutrittskontrolle oder einer Kollaborationsplattform. Und es steht im Internet, weil Mitarbeiter sich von außen verbinden. Also, von seiner Funktion her, ein Gerät an der Grenze, das interne Daten trägt.

Die Entscheidung, die der Administrator braucht, lässt sich in fünf Schritten fassen. Erstens: feststellen, ob das Produkt überhaupt genutzt wird und in welcher Version, denn viele Organisationen haben Kommunikationsserver geerbt, von denen die IT nicht weiß, dass sie noch laufen. Zweitens: patchen vor dem 21., wo möglich, und wenn nicht, das Gerät aus dem Internet nehmen oder einschränken, denn drei Tage reichen in einer großen Organisation meist nicht für einen Änderungszyklus. Drittens: nach der Spur des eingebetteten Kontos suchen: Konferenzen, die niemand geplant hat, Nutzer, die kein Team angelegt hat, und Anmeldungen von unerwarteten Adressen. Viertens: jedes Geheimnis rotieren, das durch das Gerät lief. Fünftens: den Katalog als Signal zum Produkt lesen und nicht zur Lücke: acht Lücken in einer Charge heißen, die Prüfung muss alle vier Komponenten umfassen und nicht eine.

Die Acronis-Seite verdient eine kurze Pause, weil sie eine wichtige Grenze des Katalogs zeigt. Das Plugin mit den zwei Lücken läuft in einer Shared-Hosting-Umgebung, und seine Lücken erhöhen lokale Rechte. Laut dem Update des Canadian Centre for Cyber Security am selben Tag sind betroffen Versionen vor 1.9.3.1039. Das Problem: solche Plugins werden auf Servern installiert, auf denen ein Anbieter Dutzende Websites hostet, eine lokale Lücke bei einem Anbieter bedeutet also, dass eine kompromittierte Website ihre Nachbarn erreichen kann.

Die allgemeine Lehre: der Katalog ist keine Liste von Lücken mehr, sondern eine Produktkarte. Wer ihn Eintrag für Eintrag liest, sieht zehn Zeilen; wer ihn nach Produkt liest, sieht zwei Botschaften: einen Kommunikationsserver, der methodisch geprüft wird, und ein Backup-Plugin, das aus gemeinsam genutzten Umgebungen heraus ausgenutzt wird. Eine gute Reaktion beginnt bei der zweiten, weil sie die Zahl der Zeilen verringert, die man in der nächsten Charge liest.

Was unbekannt bleibt: wer diese Lücken ausnutzt, ob sie in Erpressungsangriffen verwendet wurden und wie viele infizierte Geräte es in der Region gibt. Fest steht: eine große Cybersicherheitsbehörde sah Belege für die Ausnutzung von acht Lücken in einem Produkt, eine davon sind fest verdrahtete Zugangsdaten, die ein Update allein nicht behebt, die Frist betrug drei Tage, und viele Organisationen wissen noch nicht, dass dieser Server Teil ihres Netzes ist.

Mehr auf dieser Seite: die 22 CISA-Lücken, die Cisco-Lücke mit Score 10 und der Sandbox-Ausbruch bei ServiceNow.

Auch auf Arabisch: النسخة العربية.
