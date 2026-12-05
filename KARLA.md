# KARLA auf einen Blick

## Was ist KARLA?

KARLA ist ein Demonstrator für eine Carsharing-App. Er zeigt, wie mehrere Teams gemeinsam **eine** App bauen können, ohne sich gegenseitig auszubremsen.

Die App besteht aus zwei Teilen:

- **Eine schlanke native App** für iPhone und Mac. Sie stellt nur den Rahmen bereit: Navigation, einen gemeinsamen Speicher und einen Nachrichtenkanal zwischen den Bereichen.
- **Sechs eigenständige Fachbereiche**, die je ein Team verantwortet: Start, Buchung, Fahrt, Vertrag, Abrechnung und Flotte. Jeder Bereich ist eine Webseite, die in der App angezeigt wird.

Für die Kundin wirkt das wie eine einzige, durchgängige App.

## Was zeigt die Demo?

Eine vollständige Kundenreise in etwa zehn Minuten:

1. **Anmelden** auf der Startseite.
2. **Fahrzeug buchen** über eine Stadtkarte mit Stationen, Fahrzeugklassen und Preisanzeige.
3. **Schadenkontrolle** vor der Fahrt, mit Fotoaufnahme für neue Schäden.
4. **Fahrt** mit Entriegeln, Zwischenstopp und laufender Kostenanzeige.
5. **Abrechnung** mit Monatsübersicht und Beleg.

Ohne Anmeldung sind die geschützten Bereiche gesperrt und verweisen auf die Startseite.

## Warum ist das interessant?

- **Teams liefern unabhängig aus.** Ein Fachbereich kann geändert und veröffentlicht werden, ohne dass ein neues App-Release nötig ist.
- **Die App bleibt einfach.** Fachlogik steckt ausschließlich in den Bereichen der Teams, nicht in der App selbst. Das senkt Aufwand und Risiko bei App-Updates.
- **Lose Kopplung.** Die Bereiche kennen sich nicht direkt. Sie melden fachliche Ereignisse wie „Buchung bestätigt“, und wer sich dafür interessiert, reagiert darauf. Neue Teams können sich anschließen, ohne bestehende zu ändern.
- **Einheitliches Erscheinungsbild.** Alle Bereiche nutzen dasselbe Designsystem. Ein neues Farbschema oder der Dunkelmodus wirken sofort überall.
- **Transparenz.** Eine Entwickler-Konsole zeigt live, welche Ereignisse fließen und welcher Bereich worauf reagiert.

## Was KARLA bewusst nicht ist

- **Kein Produkt.** Es gibt keine echte Anmeldung. Alle Daten sind Beispieldaten.
- **Keine Technologieentscheidung.** Die verwendete Web-Technik ist für die Demo gewählt. Die endgültige Auswahl steht noch aus.
- **Android** wird von der App-Basis unterstützt, ist aber nicht Teil dieser Demo.

