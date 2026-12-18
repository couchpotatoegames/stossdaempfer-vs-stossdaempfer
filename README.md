# Stoßdämpfer vs. Stoßdämpfer (Standalone)

Eigenständiges Browser-Trumpfspiel (kein Mighty-Cats-Projekt, eigenes Spiel/Projektordner).  
Spielkonzept: Karten generieren, Werte vergleichen, Trumpf spielen.

## Spielprinzip

Modellname, Einsatzjahre, Bauart und Einsatzprofil eingeben – der Generator zeichnet daraus einen Stoßdämpfer als SVG-Karte. Jede Karte bekommt Werte (Gewicht, Geschwindigkeit, Ausdauer, Stärke), Seltenheit und ggf. eine Spezialfähigkeit.

- **Trumpf-Konzept bleibt erhalten:** generierte Karten mit vergleichbaren Werten.
- **Thema:** Stoßdämpfer statt Katzen.
- **Grafik:** generative SVG-Stoßdämpfer (kein Katzen-SVG).
- **Sound:** einfache Synth-Hydraulikgeräusche im Browser (WebAudio).

## Reale Stoßdämpfer-Namen (aus dem Web)

Der Namenspool verwendet reale Hersteller-Serien/Modelllinien (als Karten-Namen), u. a.:

- BILSTEIN: B4, B6, B6 Performance, B8, B10, B12, B14, B16, EVO S, EVO SE, EVO R (Quelle: bilstein.com Produktlinien/Katalog)
- Sachs (ZF): Super Touring, Advantage, Performance
- KONI: Special Active, STR.T, Sport, Heavy Track, Raid
- Monroe: Original, OESpectrum, Reflex, Adventure, Magnum
- KYB: Excel-G, Gas-a-Just, MonoMax, New SR Special
- Öhlins: Road & Track
- Boge: Automatic

## Start

`index.html` im Browser öffnen – fertig. Keine Installation, kein Build nötig.

Optional lokal per Server:

```bash
python3 -m http.server 8000
```

## Projektstruktur

```
Stoßdämpfer-vs-Stoßdämpfer/
├── index.html            # Spiel (HTML + CSS + JS in einer Datei)
├── anleitung.html        # Spielanleitung
├── app.json              # App-Manifest
├── VERSION
├── README.md
├── sounds/               # (aus Vorlage übernommen, aktuell nicht primär genutzt)
├── docs/                 # Doku/Assets
└── tools/                # Hilfsskripte
```

## Entwicklung

```bash
python3 tools/check-syntax.py
```

## Hinweis

Dieses Projekt ist eine eigenständige Kopie/Neuentwicklung auf Basis des Karten-Generator-Konzepts, aber inhaltlich als eigenes Stoßdämpfer-Spiel angelegt.
