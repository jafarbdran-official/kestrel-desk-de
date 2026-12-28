---
title: "Ryanair: Daten von einer halben Million Passagiere über einen Zahlungsdienstleister abgeflossen, und das Risiko ist nicht die Karte, sondern der Buchungscode"
date: "2026-12-12"
category: "Technik"
slug: "ryanair-daten-500000-passagiere-apexx"
summary: "Ryanair hat erklärt, eine Sicherheitslücke bei einem externen Zahlungsdienstleister, APEXX, habe die persönlichen Daten von rund 500.000 Passagieren offengelegt, darunter Namen, Kontaktdaten und Buchungscodes. Die Airline erklärte, keine Zahlungsinformationen seien betroffen und die eigenen IT-Systeme nicht kompromittiert worden, berichten The Irish Times und Al Jazeera."
cover: "/assets/covers/ryanair-daten-500000-passagiere-apexx.webp"
tags: ["Technik"]
---

Das Unternehmen erklärte, eng mit APEXX zusammenzuarbeiten, um Art und Umfang des Vorfalls zu verstehen und die Folgen für Einzelne zu bewerten, alle betroffenen Kunden zu benachrichtigen und Maßnahmen umzusetzen, um diese Buchungen vor unbefugten Eingriffen zu schützen. Es fügte hinzu, APEXX verarbeite bis zur vollständigen Klärung keine Ryanair-Zahlungen mehr.

Der Satz, bei dem man stehen bleiben sollte, ist nicht die Zahl der Betroffenen, sondern „diese Buchungen vor unbefugten Eingriffen zu schützen". Viele werden fragen, worin die Gefahr besteht, wenn die Karte nicht gestohlen wurde. Die Antwort: Abgeflossen ist der verwaltungstechnische Schlüssel zur Buchung, nicht das Zahlungsmittel. Bei den meisten Airlines wird eine Buchung mit einem kurzen Buchungscode plus einem Nachnamen verwaltet, und wer beides hat, kann die Buchung öffnen, Sitz, Flug oder Kontaktdaten ändern und manchmal eine Erstattung verlangen oder Leistungen hinzufügen. Der Buchungscode ist in der Praxis ein Passwort, wird aber nicht so behandelt: Er ist kurz, dauerhaft, wird nie geändert und per E-Mail mit allen an der Reise Beteiligten geteilt.

Das ist nicht theoretisch. Auf den meisten Airline-Websites öffnet die Eingabe von Buchungscode und Nachnamen die Seite zur Buchungsverwaltung, auf der Sitze und Gepäck geändert, Kontaktdaten ergänzt und kostenpflichtige Leistungen bestellt werden. Ein zweiter Faktor wird dort nicht verlangt, weil das Design annimmt, wer Code und Namen habe, sei der Passagier. Diese Annahme war vernünftig, als der Code auf einem persönlich übergebenen Blatt Papier stand; sie ist es nicht mehr, wenn der Code Zahlungsdienstleister, Vermittler und E-Mail durchläuft.

Weil die abgeflossenen Daten Name, Kontaktdaten und Buchungscode zusammen enthalten, muss ein Angreifer nichts raten. Er kann eine Nachricht bauen, die von der Airline zu kommen scheint, mit Name, Reisedatum und Buchungscode des Passagiers, und ihn bitten, „Zahlungsdaten zu bestätigen", „einen Tarifunterschied zu zahlen" oder „Reiseinformationen zu aktualisieren". Mit diesen Angaben liest sich die Phishing-Nachricht weniger wie ein Versuch und mehr wie eine offizielle Mitteilung.

Daraus entsteht die zweite Risikoschicht, die vor dem Flug selbst kommt: Ein Passagier, der weiß, dass seine Daten abgeflossen sind, ist eher bereit, mit jedem zusammenzuarbeiten, der vorgibt, seine Buchung zu schützen. Kampagnen nach jeder Leak-Welle nutzen genau das aus, nicht nur in den ersten Tagen, sondern Wochen später, wenn die Menschen den Vorfall vergessen haben und die Daten noch gültig sind.

Es hilft, zu trennen, wer tatsächlich betroffen ist. Nicht jeder, der je mit der Airline geflogen ist, sondern wer eine aktuelle oder jüngere Buchung über den betroffenen Zahlungsweg hat. Am stärksten gefährdet sind Menschen mit einem Flug in den kommenden Wochen, Menschen, die für andere gebucht haben (und damit mehrere Buchungen auf fremde Namen halten), und alle, die über diesen Weg gezahlt haben und noch nicht gereist sind. Wer gereist ist und eine abgeschlossene Buchung hat, ist weniger betroffen, seine Daten liegen aber weiterhin im Leak.

Der Bericht von Al Jazeera ergänzt, dass andere Unternehmen in denselben Tagen über ähnliche Vorfälle berichteten, was nahelegt, dass es sich nicht um einen Einzelfehler bei einem Anbieter handelt, sondern um Druck auf die Ebene der Zahlungsdienstleister selbst. Gerade diese Ebene sammelt eine andere Mischung sensibler Daten: Sie sieht Namen, Kontaktdaten und Bestellreferenzen, sieht teils Kartendaten und arbeitet an der Schnittstelle vieler Systeme, die sie nicht kontrolliert.

Die Frage an Airlines lautet nicht „Waren wir betroffen?", sondern „Was darf der Inhaber eines Buchungscodes damit tun?". Reicht der Code allein, um einen Flug zu ändern oder eine Erstattung zu verlangen, dann ist er ein Zugangsmittel und sollte so behandelt werden: zusätzliche Prüfung bei jeder sensiblen Änderung, sofortige Mitteilung an den Passagier bei jeder Änderung und die Möglichkeit, den Code neu auszustellen. Das sind einfache technische Maßnahmen, die aber mit einer alten Branchengewohnheit kollidieren, den Buchungscode als Information statt als Befugnis zu behandeln.

Es gibt eine breitere Lehre über die Zahlungskette. Die Airline erklärte, ihre eigenen Systeme seien nicht kompromittiert worden, was wahrscheinlich stimmt und dem Passagier nicht hilft. Aus Sicht des Reisenden lagen die Daten über ihn bei einem Dritten, der für die Airline arbeitete, eine Partei, zu der er keine Beziehung und keine Möglichkeit der Bewertung hatte. Reisezahlungen sind voll solcher Parteien: Gateways, Reisedienstleister, Vertriebsvermittler. Ein großes Unternehmen wird heute danach beurteilt, was es an seinen Rändern tut, nicht nur auf den eigenen Servern.

Was ein betroffener Reisender tun sollte: niemals einen Link in einer Nachricht nutzen, die von der Airline zu stammen behauptet, stattdessen die App der Airline öffnen oder die Adresse selbst eintippen, die Buchung selbst prüfen, jede nicht selbst vorgenommene Änderung sofort melden und jedes Telefonat ablehnen, das einen Bestätigungscode oder Kartendaten verlangt. Und wer über einen für andere Buchungen mitgenutzten Weg gezahlt hat, sollte seine Kartenabrechnungen prüfen, statt sich auf die Darstellung der Airline zu verlassen.

Automatische Übersetzung des Originals; nicht von einem menschlichen Redakteur gegengelesen. Die arabische Ausgabe ist die maßgebliche Fassung.
