# EN-16931 Offline Viewer (Onefile HTML)

Lokales, browserbasiertes Offline-Tool in einer einzigen HTML-Datei (`index.html` bzw. `viewer.html`), um elektronische Rechnungen nach **EN 16931** (insbesondere **XRechnung** und **ZUGFeRD** im XML-Format) lokal in eine menschlich lesbare und druckbare Ansicht umzuwandeln.

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/a529da03-fc79-41be-bb8d-ad4429b4fa88" />


## Merkmale

- **Onefile-Aufbau:** Alles (HTML, CSS und JavaScript) liegt in einer einzigen Datei.
- **100 % Offline & ohne Server:** Keine externen Anfragen, keine CDN-Links, kein Backend.
- **Keine externen Bibliotheken:** Reines HTML5, CSS3 und Vanilla JavaScript (`DOMParser`, `FileReader`).
- **Ursprungsformat sichtbar:** Erkennt die Syntax und Regelwerk-/Profil-Angaben (z. B. UN/CEFACT CII, OASIS UBL, XRechnung, ZUGFeRD) und zeigt sie in UI und Druckansicht an.
- **PDF-Export ueber den Browser:** Druckoptimiertes Layout (`@media print`) fuer `window.print()` / "Als PDF speichern".
- **Windows-Systemschrift:** Nutzt `Segoe UI` (sowie `Consolas` fuer technische IDs und Codes).
- **Reines ASCII:** Quellcode und Dokumentation sind auf ASCII-Zeichen (<= 127) beschraenkt; Umlaute und Sonderzeichen stehen als HTML-Entities oder JS-Escapes.

## Schnellstart

1. Die `.html`-Datei aus dem Repository lokal speichern.
2. Die Datei per Doppelklick im Webbrowser oeffnen (z. B. Edge, Chrome, Firefox).
3. Eine EN-16931-XML-Datei per Datei-Auswahl oder Drag-and-Drop laden.
4. Bei Bedarf ueber die Druckfunktion des Browsers als PDF speichern oder ausdrucken.

## Unterstuetzte Formate und Strukturen

- **UN/CEFACT Cross Industry Invoice (CII)** (`CrossIndustryInvoice`)
- **OASIS UBL** (`Invoice`, `CreditNote`)
- **XRechnung** und **ZUGFeRD** (sofern als XML bzw. erkennbarer XML-Anteil vorliegend)

Hinweis: Bei hybriden ZUGFeRD-PDF-Dateien ist ohne externe PDF-Parser-Bibliotheken nur ein einfacher, unkomprimierter XML-Fund moeglich. Fuer zuverlaessige Ergebnisse empfiehlt sich die direkte XML-Datei.

## Wichtiger Hinweis zur Aufbewahrung (GoBD)

Diese Ansicht dient ausschliesslich der menschlichen Lesbarkeit und visuellen Pruefung. Massgeblich und steuerlich relevant ist die strukturierte XML-Datei selbst. Diese muss unveraendert und revisionssicher (GoBD-konform) archiviert werden.

## IT-Sicherheit und Coding Guidelines

- **Kein XSS / keine Code-Injection:** Keine Verwendung von `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write()`, `eval()` oder `new Function()`. Eingelesene XML-Werte werden ausschliesslich ueber `textContent` und sichere DOM-Methoden eingefuegt.
- **Keine unsicheren URIs:** Aus XML-Inhalten werden keine `javascript:`- oder `data:`-Links erzeugt.
- **XML-Parsing:** Nutzt `DOMParser` (`application/xml`) mit Pruefung auf `<parsererror>` und namespace-unabhaengigen Zugriffen (`localName` / `getElementsByTagNameNS`).
- **Dateigroessenlimit:** Begrenzt die maximale Dateigroesse (z. B. 10 MB) vor dem Einlesen.
- **Strikter Modus & Kapselung:** `"use strict";`, saubere Trennung von Parsing, Format-Erkennung, Normalisierung und Darstellung ohne globale Variablenflut.

## Testen

1. **Standard-Rechnungen (CII & UBL):** Testbelege mit verschiedenen Steuersaetzen, Positionen, Zahlungsbedingungen und Leitweg-ID bzw. Bestellnummer pruefen.
2. **Sonderfaelle:** Gutschriften/Stornos, Kleinunternehmer ohne USt-IdNr. und fehlende optionale Felder testen.
3. **Druckansicht:** Seitenumbruch, ausgeblendete Bedienelemente und Darstellung des Ursprungsformats im PDF-Druck kontrollieren.
4. **Negative Tests:** Fehlerhaftes XML, Payload-Strings in Textfeldern (z. B. `<script>`) und uebergrosse Dateien gegen das Fehlerhandling pruefen.

## Projektstruktur

- `en16931-viewer.html` (oder `index.html`) - Eigenstaendige Offline-Anwendung
- `README.md` - Projektdokumentation
