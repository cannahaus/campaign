---
title: "spd-staerkt-schwarzmarkt.de"
Alternatives: 
  - will-die-spd-den-schwarzmarkt.de
  - spd-und-der-schwarzmarkt.de
  - spd-blockade-schwarzmarkt.de
  - spd-liebt-schwarzmarkt.de
  - spd-hamburg-legal-blockiert.de
  - spd-schwarzmarktpolitik.de
  - spd-verantwortung-schwarzmarkt.de
  - spd-hamburg-bundesrecht-ignoriert.de
subtitle: "Eine Satire-Kampagnenseite: SPD Hamburg bevorzugt Schwarzmarkt über Bundesrecht"
version: "1.0"
status: "Live"
---

# 🏛️ SPD Hamburg: Lieber Schwarzmarkt als Bundesrecht

> **Satire-Kampagnenseite | Keine offizielle SPD-Website**

## 📋 Projektüberblick

Wir entwickeln eine zeitgemäße, satirische Kampagnenseite zur politischen Situation der Cannabis-Umsetzung in Hamburg. Die Seite informiert mit Humor und kritischem Blick über die bewusste Blockade des Bundesgesetzes auf Bezirksebene – SPD Hamburg hätte das Gesetz umsetzen können, lehnt es aber ab und unterstützt damit indirekt den Schwarzmarkt.

### ⚖️ Wichtige Hinweise zur Satire-Kennzeichnung

Die Seite muss unmittelbar als **Satire/Parodie** erkennbar sein:
- ✓ Klare Lizenzierung im Footer
- ✓ Ausführliche About-Seite
- ✓ Meta-Tags für Suchmaschinen

**verwenden:**
- SPD-Logo oder offizielle Markenzeichen
- Offizielle SPD-Schriftarten
- ❌Übernahme von SPD-Claims

---

## 🛠️ Technischer Stack

| Komponente | Technologie |
|---|---|
| **Frontend-Framework** | Vue 3 + Vite |
| **Sprache** | TypeScript |
| **Styling** | TailwindCSS |
| **Routing** | Vue Router |
| **State Management** | Pinia (optional) |
| **Content** | Markdown/MDX (optional) |
| **Hosting** | Netlify / Vercel |

### Performance & Standards
- Responsive Design (Mobile First)
- DSGVO-konform (Privacy-freundlich)
- SEO-optimiert
- Barrierearmut nach WCAG-Standard

---

## 🎨 Design & Corporate Identity

### Farbwelt
Die Website folgt einem **eigenständigen, modernen Design**:
- **Primärfarbe:** Rot (Bezug zu SPD-Tradition, aber eigenständig)
- **Sekundärfarbe:** Weiß/Neutral
- **Akzente:** Grau/Dunkelgrau für Tiefe

### Design-Prinzipien
- ✅ Modern und clean
- ✅ Kampagnen-Stil mit hohem Erkennungswert
- ✅ Klare, leserliche Typografie
- ✅ Ausreichend Whitespace

### Satire-Kennzeichnung (sichtbar auf jeder Seite)
```
┌─────────────────────────────────────┐
│  ⚠️  SATIRE / PARODIE – NICHT OFFIZIELL  │
└─────────────────────────────────────┘
```

## Content-Anforderungen (Seiten & Sektionen)

### 1) Hero / Landing
- Headline: “Bund beschließt – Bezirk blockiert”
- Subline: Kurzer Satz zur Blockade der Umsetzung des Cannabisgesetzes
- 2 CTAs:
  - “Petition unterschreiben” → https://www.openpetition.de/petition/online/hamburg-setzt-endlich-das-cannabisgesetz-um-legaler-anbau-darf-nicht-an-willkuer-scheitern
  - “Fundraising unterstützen” → (GoFundMe-Link als Konfiguration)
- Oben rechts/oben sichtbar: “SATIRE / PARODIE” Badge

### 2) Zitate-Sektion (mit Quellen)
Zwei Spalten:
- **Zitate Tschentscher** (gegen Legalisierung/Umsetzung) – **nur mit belastbarer Quelle**
- **Zitate der oberen Baubehörde (BSW / Amt für Bauordnung und Hochbau)** – z.B. Empfehlung / Einordnung / befristete Genehmigung
Technik:
- Zitate werden in `/src/content/quotes.json` gepflegt:
  - { speaker, role, quote, date, source_title, source_url }
UI:
- Quote-Cards mit Quellenlink (immer anklickbar)
Wichtig:
- Keine erfundenen Zitate. Wenn keine Quelle vorhanden: Placeholder “Quelle folgt”.

### 3) Zeitstrahl (Timeline)
Komponente `Timeline.vue`:
- Datenpunkte aus `/src/content/timeline.json`
- Enthält: Datum, Eventtitel, Kurzbeschreibung, Link zu Quelle (optional)
- Darstellung: vertikal (mobile), horizontal/zweispaltig (desktop)

### 4) Presseberichterstattung
Sektion “Presse”
- Kartenlayout mit Logos als neutrale Platzhalter (keine fremden Markenlogos ohne Rechte)
- Pro Beitrag: Medium, Titel, Datum, Link
- Optional: Embed für YouTube (z.B. Extra 3), falls erlaubt:
  - Lazy-loading iframe, DSGVO-freundlich (click-to-load)

### 5) Petition + Fundraising (immer sichtbar)
- Sticky “Support Bar” am unteren Rand (mobil) oder rechts (desktop)
- Zwei Buttons + kleine Fortschrittsanzeige (optional manuell gepflegt)
- URLs über ENV konfigurieren:
  - VITE_PETITION_URL
  - VITE_GOFOUNDME_URL

### 6) Standortsuche (optional)
Sektion mit Kriterien:
- Fläche (z.B. 80–200 m², flexibel)
- Gebiet: Gewerbe/Industrie
- 200m Abstand zu sensiblen Einrichtungen
- Starkstrom/Wasser/Sanitär
CTA:
- “Hinweis senden” → Mailto oder Formular (Formspree/Netlify Forms)

## Satire-/Parodie-Hinweise (Pflicht)
- Header: dauerhaftes “SATIRE / PARODIE – nicht offiziell” Label
- Footer: klarer Hinweis + Haftungsausschluss
- `/about` Seite: ausführlicher Hinweis (wer dahinter steht, Zweck, keine offizielle SPD-Seite)
- Meta-Tags: `og:description` enthält “Satire/Parodie”
- Keine Verwendung offizieller SPD-Logos, -Schriftarten, -Claim-Assets

Footer-Text (Beispiel):
> Diese Website ist Satire/Parodie und steht in keiner Verbindung zur SPD, dem Senat der Freien und Hansestadt Hamburg oder dem Bezirksamt Hamburg-Mitte.

## Strukturvorschlag
- /src
  - /components
    - Header.vue (Satire badge)
    - SupportBar.vue (Petition/Fundraising)
    - QuoteCard.vue
    - Timeline.vue
    - PressCard.vue
  - /pages
    - Home.vue
    - About.vue
    - Press.vue (optional)
  - /content
    - quotes.json
    - timeline.json
    - press.json
  - /styles
- /public

## Copy-Ton
- Pointiert, kampagnenhaft, factual mit scharfem Sarkasmus:
  - "SPD Hamburg bevorzugt Schwarzmarkt über Bundesrecht" als Kernthese
  - "Bewusste Blockade" statt "Verzögerung"
  - Keine erfundenen Fakten – nur dokumentierte Weigerung nutzen
  - Zitate nur mit Quelle oder als Platzhalter
  - Augenzwinkern über die absurde Situation: Bundesgesetz blockieren führt zu mehr Schwarzmarkt

## Done-Kriterien
- Lighthouse > 90 (Performance/Accessibility/SEO)
- Mobile-first, schnelle Ladezeiten
- Klarer Satire-Hinweis: sichtbar innerhalb 1 Sekunde nach Laden
- Alle Zitate/Behauptungen mit Quellenlinks (wo möglich)
