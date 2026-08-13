# Rasenpflege Lippstadt — Website (Platzhalter-Branding „Sattgrün")

Statische One-Page-Website für einen Rasenpflege-Betrieb in Lippstadt. Die
gesamte Seite ist eine einzige, self-containede `index.html` (deutsch, keine
externen Ressourcen, keine Build-Pipeline). Firmenname, Kontaktdaten,
Kennzahlen und Kundenstimmen sind bewusst Platzhalter — die Seite trägt
deshalb `<meta name="robots" content="noindex, nofollow">`, damit sie nicht
versehentlich indexiert wird, solange die Inhalte nicht echt sind.

## Lokale Vorschau

```
python -m http.server
```

Danach `http://localhost:8000/` im Browser öffnen.

## Deployment

Die Seite wird unverändert über GitHub Pages ausgeliefert (Branch `main`,
Pfad `/`, kein Build-Schritt). Jeder Push auf `main` aktualisiert die Live-Version.

## Go-Live-Checkliste

Vor dem produktiven Einsatz müssen folgende Platzhalter ersetzt werden:

- [ ] Echten Firmennamen einsetzen — „Sattgrün" ist ein Arbeitstitel;
      Marken-/Handelsregister-Check ist noch offen.
- [ ] Kontaktdaten ersetzen — aktuell Musterdaten:
      Telefon `02941 123 456`, Mobil `0151 23456789`,
      E-Mail `info@sattgruen-rasenpflege.de`, Adresse `Musterstraße 12`.
- [ ] Beispiel-Kennzahlen im Stats-Band durch echte Zahlen ersetzen
      (im Markup per Fußnote markiert).
- [ ] Beispiel-Kundenstimmen durch echte Referenzen ersetzen
      (im Markup per Fußnote markiert).
- [ ] Impressum-/Datenschutz-Dialoge ausfüllen — Platzhalter stehen in
      `[Klammern]` am Seitenende.
- [ ] Formular-Backend anbinden — aktuell ein `mailto`-Demo ohne echten
      Versand.
- [ ] SVG-Illustrationen durch echte Projektfotos ersetzen.
- [ ] `noindex`-Meta-Tag entfernen, sobald alle obigen Punkte erledigt sind.
