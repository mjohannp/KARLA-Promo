# KARLA Promo

Promo-Material für **KARLA**, einen Demonstrator für eine Carsharing-App. KARLA zeigt, wie mehrere Teams gemeinsam eine App bauen können, ohne sich gegenseitig auszubremsen: eine schlanke native App stellt Navigation, Speicher und einen Nachrichtenkanal bereit, während sechs eigenständige Fachbereiche (Start, Buchung, Fahrt, Vertrag, Abrechnung, Flotte) als Webseiten darin laufen.

Mehr dazu in [KARLA.md](KARLA.md).

## Inhalt

| Datei / Ordner | Beschreibung |
| --- | --- |
| [KARLA.md](KARLA.md) | Überblick über KARLA, die Demo-Kundenreise und die Design-Entscheidungen |
| [webviewshell-konzept.html](webviewshell-konzept.html) | Kurzkonzept zum WebViewShell-Ansatz (ein Rahmen, viele unabhängige Module) |
| [naviginationsstruktur.png](naviginationsstruktur.png) | Grafik der Navigationsstruktur |
| [Slideshow/](Slideshow/) | Screenshots der Kundenreise, chronologisch benannt (`01.png` bis `17.png`), jeweils auf 50 % verkleinert |
| [Slideshow/slideshow.html](Slideshow/slideshow.html) | Self-contained Slideshow zum Anzeigen der Screenshots |

## Slideshow ansehen

Die Slideshow ist eine einzelne HTML-Datei ohne Abhängigkeiten. Einfach im Browser öffnen:

```sh
open Slideshow/slideshow.html
```

Steuerung:

- **Zurück / Weiter** per Buttons oder Pfeiltasten
- **Leertaste** startet und pausiert den automatischen Ablauf (alle 2,5 s)

## Hinweis

KARLA ist ein Demonstrator, kein Produkt. Es gibt keine echte Anmeldung, alle Daten sind Beispieldaten.