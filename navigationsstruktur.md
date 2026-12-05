# Navigationsstruktur

Notation: `tab("ansicht")`.
Ansichten wechseln über den Status. Der Status kann über Routen beeinflusst werden.

## Team „Home“ – Tab `home`

**Ansicht `welcome`**

- Inhalt: Hero, Logo, Slogan, Wer sind wir
- FAQ → `home("faq")`
- Kunde werden (registrieren) → `contract("register")`
- Login (anmelden) → `contract("login")`

**Ansicht `faq`**

- Rückweg: → `home("welcome")` (nicht angemeldet) oder `home("logged_in")` (angemeldet)

**Ansicht `logged_in`**

- Neue Buchung → `booking("new")`
- Laufende oder anstehende Buchung → `ride("pre_ride")`
- Profil bearbeiten → `contract("profile")`
- Vergangene Fahrten → `finance("history")`
- Abmelden → `shell("logout")` → `home("welcome")`

## Team „Booking“ – Tab `booking`

**Ansicht `new`**

- Fahrzeuge über Karte finden
- Buchung durchführen
- Buchung bestätigt → `ride("pre_ride")`

## Team „Ride“ – Tab `ride`

**Ansicht `pre_ride`**

- Anzeige der zukünftigen oder laufenden Fahrt
- Fahrt antreten → `ride("riding")`
- Schadenkontrolle anstoßen → `fleet("damage_control")` → `ride("pre_ride")`

**Ansicht `riding`**

- Knöpfe für öffnen, pausieren usw.
- Ende → `ride("post_ride")`

**Ansicht `post_ride`**

- Ende → `home("logged_in")`

## Team „Contract“ – Tab `contract`

**Ansicht `register`**

- Registrierungsformular
- Ende → `contract("login")`

**Ansicht `login`**

- Login-Dialog
- Login erfolgreich → `home("logged_in")`

**Ansicht `profile`**

- Formular mit Profildaten
- Ende → `home("logged_in")`

## Team „Finance“ – Tab `finance`

**Ansicht `history`**

- Vergangene Fahrten / Abrechnung
- Ende → `home("logged_in")`

## Team „Fleet“ – Tab `fleet`

**Ansicht `damage_control`**

- Anzeige vorhandener Schäden
- Melden neuer Schäden
- Ende → `ride("pre_ride")`

## Offen (bewusst nicht definiert)

- Inhalt von `ride("post_ride")`
- Einstieg in die FAQ aus `logged_in`
