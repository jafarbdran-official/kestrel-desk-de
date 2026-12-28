---
title: "742.000 Buchungen auf dem Server des Angreifers: Frontiers Daten verließen das Haus durch eine alte Tür"
date: "2026-12-17"
category: "Technik"
slug: "742-000-buchungen-auf-dem-server-des-angreifers"
summary: "Mitte September beobachteten Forscher von Cybernews einen Server, der offen im Internet stand. Als sie seine Dateien öffneten, fanden sie neun CSV-Dateien mit Buchungen von Frontier Airlines: mehr als 742.000 Reservierungen, die älteste von 2018, die jüngste von September 2026. Die Dateien lagen nicht auf den Systemen der Fluggesellschaft. Sie lagen auf einem Server, den der Angreifer kontrollierte."
cover: "/assets/covers/742-000-buchungen-auf-dem-server-des-angreifers.webp"
tags: ["Technik"]
---

Dieses Detail verändert die Lesart des Vorfalls. Bei den meisten Pannen sagt uns die Erklärung des Unternehmens, was entwendet wurde und wann. Hier liegt der Beweis bei der anderen Seite: Exploit-Code, Login-Skripte und Buchungsdateien an einem Ort. Der Server wurde am 25. September geschlossen beobachtet. Frontier wurde am 2. Oktober informiert. Die Fluggesellschaft hat die Darstellung der Forscher weder bestätigt noch bestritten.

### Was die Dateien enthielten

Die Feldliste ist schwer: vollständige Namen, Telefonnummern und E-Mail-Adressen, Wohnanschriften, Buchungsreferenzen, Abflug- und Zielflughäfen, Zeitstempel von Buchung und Änderung und in einigen Datensätzen vollständige Kartendaten statt der letzten vier Ziffern.

Diese Kombination ist das eigentliche Risiko, nicht die Schlagzeilenzahl. Eine vollständige Karte öffnet die Tür zu Zahlungsbetrug. Ein echter Reiseplan öffnet eine zweite Tür: eine Nachricht, die wie von der Airline aussieht, eine echte Buchungsreferenz zitiert und einen Fluggast bittet, Angaben zu bestätigen, bevor ein „gestrichener Flug“ oder eine „Umbuchung“ kommt. Beide Betrugsarten nähren einander, weshalb die Airline seit November vor einer Phishing-Kampagne warnt.

Es lohnt auch Genauigkeit: 742.000 Buchungsdatensätze sind nicht 742.000 Passagiere. Eine Buchung kann mehrere Reisende tragen, und eine Datei wird bei jeder Änderung dupliziert. Frontier hat nicht gesagt, wie viele Karten oder wie viele Passagiere betroffen sind.

### Wie der Angreifer hineinkam

Das Exploit-Material auf dem Server zeichnet eine Kette, die sich rückwärts liest. Der Angreifer nutzte Geheimnisse aus einer web.config-Datei, die offenbar preisgegeben war, fälschte ein Login-Cookie und umging die Authentifizierung. Das erlaubte einen bösartigen Datei-Upload, mit dem eine bekannte Lücke zur entfernten Codeausführung in älteren Versionen des Content-Management-Systems Umbraco ausgenutzt wurde, registriert als CVE-2019-25137. Die Version, auf die der Code verweist, erreichte im September 2023 das Ende ihrer Lebensdauer.

Am Ende der Kette installierte der Angreifer eine Web-Shell, getarnt als legitimer API-Endpunkt. Das ist der technisch lehrreichste Teil. Die Tür öffnete kein Zero-Day. Sie öffnete ein alter Schlüssel, ein bekanntes Fenster und ein System, das niemand mehr patchte, an der Kante, wo es das Internet traf.

### Warum die vollständige Karte überhaupt dort lag

Die technische Frage an die Airline ist, warum vollständige Kartendaten in einem Buchungssystem lagen. Große Händler bewahren Zahlungstoken meist beim Prozessor auf, sodass die Buchungsmaschine eine Referenz sieht, die bei einer Panne wertlos ist. Dass eine vollständige Karte in Reservierungsdateien gelangt, heißt entweder, dass der Zahlungsweg über ein System lief, das sie speicherte, oder dass alte Datensätze blieben, wo sie nicht hingehören. Jede folgende Prüfung sollte dort ansetzen und nicht bei der Datensatzzahl.

Dasselbe gilt für das Asset-Management. Die Eintrittskette brauchte keine neue Lücke. Sie brauchte ein System am Ende seiner Lebensdauer im Betrieb, eine Konfigurationsdatei mit Geheimnissen, die niemand rotiert hatte, und einen Upload-Pfad, den niemand beschränkt hatte. Jeder dieser Punkte ist billig zu beheben, und jeder einzelne hätte die Kette gebrochen.

Zum Maßstab: Vorfälle mit größeren Zahlen waren nicht immer schlimmer. British Airways traf 2018 rund 380.000 Karten, easyJet 2020 etwa neun Millionen Kunden, Cathay Pacific 9,4 Millionen Passagiere. Der Unterschied ist, dass der erste Zahlungsdaten trug und die anderen keine Karten in dieser Größenordnung. Die Datensatzzahl zieht die Schlagzeile an; der Datentyp entscheidet den Schaden.

Die Regelungslücke verschärft das. Die Vereinigten Staaten haben kein einheitliches Bundesgesetz zur Meldung von Pannen, nur Landesgesetze mit unterschiedlichen Schwellen. Ein Fluggast erfährt daher möglicherweise nie, dass seine Karte in diesen Dateien lag, es sei denn, zuerst kommt eine Phishing-Nachricht, die seine Buchungsreferenz zitiert.

### Unbequemer Kontext

Frontier hatte kein ruhiges Jahr. Das Unternehmen sieht sich gebündelten Klagen wegen Pannen im Mai und Juni gegenüber, bei denen Daten von mindestens 11.482 Personen exponiert wurden, darunter Sozialversicherungsnummern. Am 2. Oktober veröffentlichte es eine separate Meldung zu seiner Kundendienst-Datenbank, die Führerscheinnummern enthielt. Im November warnte es Fluggäste vor Phishing-Nachrichten mit echten Reservierungsdaten.

Ein Zusammenhang zwischen den drei Vorfällen ist nicht belegt. Die Abfolge sagt trotzdem etwas über die Exposition: eine Ultra-Low-Cost-Airline mit rund 170 Flugzeugen und über 3,7 Milliarden Dollar Umsatz im Vorjahr, die vollständige Kartendaten in ihrem Buchungssystem hielt und an ihrer Kante ein Content-System am Ende der Lebensdauer betrieb.

### Was sich tatsächlich schließen lässt

Ermittler fragen meist, ob das Unternehmen den Einbruch selbst bemerkt hat. Eine klare Antwort gibt es nicht. Die Forscher merkten an, dass die internen URLs und Dateien, auf die das Material des Angreifers verweist, bei ihrer Untersuchung nicht mehr erreichbar waren, was in keine Richtung etwas beweist.

Belegt ist, dass der Server zehn Tage nach der Entdeckung offen blieb. In diesem Fenster konnte jeder dieselben Dateien kopieren. Jede Reaktion auf den Vorfall muss daher annehmen, dass die Daten mehr als einmal abflossen und dass das Schließen des Servers die öffentliche Auslage beendete und nicht die Verbreitung.

Für alle, die in den letzten acht Jahren mit Frontier geflogen sind, reichen die üblichen Schritte nicht mehr: Kontoauszug beobachten, eine im Konto gespeicherte Karte ersetzen und jede Nachricht, die eine korrekte Buchungsreferenz zitiert, als Warnung behandeln und nicht als Beweis. Die Referenznummer ist kein Vertrauenszeichen mehr. Sie ist das Material der Kampagne.

Die größere Frage bleibt bei der Airline: wie viele Karten, welche Passagiere und warum noch keine Erklärung.

Mehr auf dieser Website: die Panne bei Pizza Hut Japan, die Panne bei CDS Superstores und die Panne bei der Bewertungsplattform Yotpo.
