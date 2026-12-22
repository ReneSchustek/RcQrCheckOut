# RcQrCheckOut

Shopware-6-Erweiterung für Vorkasse: Nach der Bestellung zeigt die Abschlussseite einen GiroCode. Der Kunde
scannt ihn mit seiner Banking-App, und die SEPA-Überweisung ist mit Empfänger, IBAN, Betrag und
Bestellnummer fertig ausgefüllt. Kein Abtippen, keine Zahlendreher, keine Überweisung ohne Bestellnummer.

![Abschlussseite einer Vorkasse-Bestellung mit GiroCode, Empfänger, IBAN und Betrag](docs/images/finish-page.png)

## Funktionen

| Bereich | Umfang |
|---|---|
| Abschlussseite | GiroCode nach EPC069-12 („BCD“, Version 002) mit Empfänger, IBAN in Vierergruppen und Betrag darunter |
| Bestellmail | Derselbe Code als eingebettetes Bild in der Bestellbestätigung, solange die Zahlung offen ist |
| Zahlarten | Frei wählbar, für welche Zahlarten der Code erscheint, etwa nur Vorkasse |
| Verwendungszweck | Vorlage mit `{orderNumber}` und `{amount}` |
| Prüfung | IBAN nach Mod-97, Feldlängen und Betragsspanne nach EPC; was nicht passt, wird weggelassen statt falsch kodiert |
| Verkaufskanäle | Alle Einstellungen je Verkaufskanal überschreibbar |
| Telefon | Beschriftung über dem Wert, IBAN bricht nur zwischen den Gruppen um |

<img src="docs/images/finish-page-mobile.png" alt="Der GiroCode auf der Abschlussseite am Telefon" width="300">

Der Code erscheint nur, wenn

- die Erweiterung aktiv ist,
- die Zahlart der Bestellung in der eingestellten Liste steht,
- eine gültige IBAN und ein Empfänger gepflegt sind und
- die Bestellung in Euro ist (GiroCode kennt nur EUR).

Fehlt eine Bedingung, bleibt der Code weg. Einen Seitenfehler gibt es dabei nie.

## GiroCode in der Bestellbestätigung per Mail

Unter denselben Bedingungen bekommt die Mail „Bestellbestätigung“ (`order_confirmation_mail`) den Code,
solange die Zahlung offen ist. Die Erweiterung überschreibt die Vorlage nicht; sie stellt die Variable
`rcGiroCode` bereit und bettet das Bild ein, wenn die Vorlage es verwendet. In die HTML-Fassung der
Vorlage gehört dafür dieser Baustein, etwa unter die Zahlungsart:

```twig
{% if rcGiroCode is defined %}
    <p><strong>Per Überweisung bezahlen</strong><br>
       Scannen Sie den GiroCode mit Ihrer Banking-App.</p>
    <img src="{{ rcGiroCode.cid }}" width="200" height="200" alt="GiroCode für die Überweisung">
    <p>Empfänger: {{ rcGiroCode.recipient }}<br>
       IBAN: {{ rcGiroCode.iban }}<br>
       Betrag: {{ rcGiroCode.amount|currency }}<br>
       Verwendungszweck: {{ rcGiroCode.purpose }}</p>
{% endif %}
```

`rcGiroCode.cid` ist `cid:girocode`, das eingebettete PNG (mindestens 200 Pixel, breite Ruhezone). Ein
`data:`-Bild zeigen viele Mailprogramme nicht an. In der Textfassung stehen dieselben Angaben ohne Bild.

## Voraussetzungen

- Shopware 6.7 oder 6.8
- PHP 8.2 oder neuer
- Composer-Paket `endroid/qr-code` (`^4.8`) im Shopware-Hauptverzeichnis (siehe Installation)

## Installation

**Vor der Installation die Composer-Abhängigkeit sicherstellen.** Der Shopware-Plugin-Manager
prüft `endroid/qr-code` vor der Aktivierung. Wird das Plugin per Datei-Sync/Symlink unter
`custom/plugins` betrieben (statt per `composer require` im Projekt), fehlt das Paket sonst im
Shopware-Root und die Aktivierung bricht ab. Der mitgelieferte, **idempotente** Helfer zieht es
einmalig nach (ist es bereits da, macht er nichts):

```bash
# im Shopware-Root ausführen:
custom/plugins/RcQrCheckOut/bin/ensure-deps.sh .

# unter DDEV:
ddev exec "/var/www/html/custom/plugins/RcQrCheckOut/bin/ensure-deps.sh /var/www/html"
```

Danach die Standard-Installation:

```bash
php bin/console plugin:refresh
php bin/console plugin:install --activate RcQrCheckOut
php bin/console cache:clear
```

## Konfiguration

Einstellungen → Erweiterungen → RcQrCheckOut → Konfiguration. Alle Felder sind je Verkaufskanal überschreibbar.

![Einstellungen der Bankverbindung mit Musterbank](docs/images/settings-bank-details.png)

| Feld | Bedeutung | Vorgabe |
|---|---|---|
| GiroCode anzeigen | Schaltet die Anzeige ein oder aus | an |
| QR-Code-Größe in Pixeln | 64 bis 1024 | 200 |
| Zahlarten mit GiroCode | Für welche Zahlarten der Code erscheint; leer heißt für keine | leer |
| Empfänger (Kontoinhaber) | Pflicht, höchstens 70 Zeichen | |
| IBAN | Pflicht, wird per Mod-97 geprüft | |
| BIC | Freiwillig, bei Überweisungen innerhalb des SEPA-Raums nicht nötig | |
| Verwendungszweck-Vorlage | Platzhalter `{orderNumber}` und `{amount}`, höchstens 140 Zeichen | „Bestellung {orderNumber}“ |

## Grenzen

- Nur Euro. Bestellungen in anderen Währungen bekommen keinen Code.
- Ob das Konto bei einer Bank existiert, prüft die Erweiterung nicht, nur Form und Prüfziffer der IBAN.
- In die Bestellmail kommt der Code erst, wenn die Mailvorlage den Baustein oben enthält. Die Vorlage
  wird nicht überschrieben.
- Ob eine Zahlung eingegangen ist, weiß die Erweiterung nicht; der Abgleich bleibt Sache der Buchhaltung.

## Entwicklung

```bash
composer install
composer quality   # cs-check + phpstan + test
```

## Geschwindigkeit messen

`benchmarks/` misst mit PHPBench das Zeichnen des GiroCodes, die einzige Stelle, die spürbar Zeit
kostet: Es läuft bei jedem Aufruf der Abschlussseite einer Vorkasse-Bestellung. Dazu die Größe des
Markups je Bildgröße, roh und gepackt. Aufruf gegen eine Testinstanz mit Shopware (ddev):

```bash
bash benchmarks/run.sh <instanz> <rechner>
```

Die Werte landen in `benchmarks/results.csv`, mit Datum, Fassung und Rechner. Gemessen sind
rund 11 ms für den üblichen GiroCode und 35 ms für den längsten erlaubten, bei
64 wie bei 1024 Pixeln; das Markup rund 53 KB, gepackt 3 KB. Zwei großzügige Wächter in
`QrCodeServiceTest` laufen mit den normalen Tests. Das Messprojekt kommt in kein Ausrollpaket.

## Lizenz

Proprietär (`proprietary` in `composer.json`). Entwickelt von [Ruhrcoder](https://ruhrcoder.de).
