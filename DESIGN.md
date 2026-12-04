# DESIGN.md — thymply.de (Ist-Stand)

Diese Datei beschreibt das bestehende Erscheinungsbild von thymply.de. Sie entwirft nichts Neues. Änderungen an der Seite sollen im selben Stil bleiben, auch wenn eine KI sie schreibt.

Stand: 2026-12-04, Quelle `index.html` (Commit `b7b7138`) und `fonts/`. Die Datei wird nicht ausgeliefert (`.assetsignore`).

## Zweck und Ton

Die Seite stellt die Firma Thymply und ihre Produkte vor und trägt Impressum und Datenschutzerklärung (`index.html:406-714`). Der Ton ist technisch, ruhig und dunkel: tiefschwarzer Grund, ein türkiser Akzent, viel Leerraum. Hero und Impressum sprechen in Wir-Form (`:410`, `:520`). Nur die Datenschutzerklärung duzt (`:593`, `:605`).

## Farben

Alle Grundfarben stehen als Variablen in `:root` (`index.html:19-33`).

| Name | Wert | Verwendung |
|---|---|---|
| `--bg` | `#0a0c10` | Seitenhintergrund (`:38`) |
| `--bg-card` | `#111318` | Produktkarte (`:213`) |
| `--bg-card-hover` | `#161921` | Produktkarte bei Hover (`:227`) |
| `--text` | `#f0f2f5` | Fließtext, Überschriften (`:39`, `:203`, `:329`) |
| `--text-dim` | `#9ca3af` | Nebentext: Nav-Links, Untertitel, Kartentext, Rechtstext (`:78`, `:156`, `:289`, `:334`) |
| `--text-muted` | `#6b7280` | Fußzeile, „Demnächst verfügbar“ (`:305`, `:370`, `:375`) |
| `--cyan` | `#06b6d4` | Akzent: Logo, Badge, Button, Labels, Links (`:66`, `:120`, `:167`, `:190`, `:296`, `:341`) |
| `--cyan-dim` | `rgba(6,182,212,.15)` | Badge- und Symbolfläche (`:115`, `:256`) |
| `--cyan-border` | `rgba(6,182,212,.3)` | Badge-Rahmen, Kartenrahmen bei Hover (`:116`, `:226`) |
| `--border` | `rgba(255,255,255,.07)` | Linien: Nav, Karte, Trenner, Fuß (`:59`, `:214`, `:312`, `:359`) |
| `--border-hover` | `rgba(255,255,255,.14)` | definiert, nirgends benutzt |
| `--coming` | `#f59e0b` | Status „Coming Soon“ (`:277`) |
| `--coming-dim` | `rgba(245,158,11,.12)` | Fläche für „Coming Soon“ (`:259`, `:277`) |
| (fest) `#10b981` | Grün | Status „Live“: Schrift und Punkt (`:276`, `:440`) |
| (fest) `rgba(16,185,129,.12)` | Grün, schwach | Fläche des Live-Badges (`:276`) |
| (fest) `#ffffff` → `#9ca3af` | Verlauf | Schrift der Hauptüberschrift (`:148`) |
| (fest) `rgba(10,12,16,.85)` | `--bg` mit 85 % | Hintergrund der Nav, mit Unschärfe (`:57`) |
| (fest) `rgba(6,182,212,.08)` | Türkis, schwach | Lichtkreis hinter dem Hero (`:107`) |

### Kontraste (WCAG 2.x, gerechnet mit `python3 -I`)

Halbtransparente Flächen sind auf den Untergrund gemischt gerechnet. AA verlangt 4,5:1 für normalen Text und 3:1 für großen Text.

| Text auf Hintergrund | Verhältnis | AA normal |
|---|---|---|
| `--text` auf `--bg` | 17,45 | ja |
| `--text` auf `--bg-card` | 16,57 | ja |
| `--text-dim` auf `--bg` | 7,71 | ja |
| `--text-dim` auf `--bg-card` | 7,32 | ja |
| `--text-dim` auf `--bg-card-hover` | 6,92 | ja |
| `--cyan` auf `--bg` | 8,06 | ja |
| `--cyan` auf `--cyan-dim` (Hero-Badge) | 6,52 | ja |
| `#0a0c10` auf `--cyan` (Button) | 8,06 | ja |
| `#10b981` auf Live-Badge | 6,17 | ja |
| `--text-dim` auf Lichtkreis (Hero-Untertitel) | 7,00 | ja |
| `--cyan` auf `--cyan-dim` über dem Lichtkreis (Hero-Badge) | 5,71 | ja |
| `--coming` auf `--coming-dim` (Karte normal) | 7,13 | ja |
| `--text-muted` auf `--bg` (Fußzeile) | 4,05 | **nein** |
| `--text-muted` auf `--bg-card` | 3,84 | **nein** |
| Karte „Coming Soon“ mit `opacity: .7` (`:232`): `--text-dim` | 4,12 | **nein** |
| dieselbe Karte: `--text-muted` („Demnächst verfügbar“) | 2,45 | **nein** |
| dieselbe Karte: `--coming` auf `--coming-dim` | 4,16 | **nein** |

## Schriften

Die Seite hostet alle Schriften selbst (`index.html:9-15`, F-005). Es gibt keine Verbindung zu Google (`index.html:630-635`).

| Familie | Gewichte | Einsatz | Größen |
|---|---|---|---|
| DM Sans | 300, 400, 500 (variable Datei, `font-weight: 300 500`, `:10-11`) | Grundschrift (`:40`) | 0,7 rem bis 1,2 rem |
| Sora | 600 (`:12-13`) | Logo, Hauptüberschrift, Kartentitel (`:63`, `:141`, `:280`) | 1,3 rem bis `clamp(3rem, 8vw, 6rem)` |
| Syne | 700 (`:14-15`) | Abschnittstitel, Überschriften im Rechtsteil (`:198`, `:324`) | 1,1 rem bis `clamp(1.6rem, 4vw, 2.2rem)` |

- Herkunft: Google Fonts, Subsets `latin` und `latin-ext`, abgerufen 2026-11-19 (`fonts/README.md:15-18`).
- Lizenz: SIL Open Font License 1.1 für alle drei, Lizenztexte liegen bei (`fonts/README.md:5-9`, `fonts/OFL-*.txt`).
- Größen im Kopf und Hero: Nav-Logo 1,4 rem (`:65`), Nav-Links 0,9 rem (`:80`), Badge 0,78 rem (`:119`).
- Weitere Hero-Größen: Untertitel `clamp(1rem, 2vw, 1.2rem)` (`:155`), Button 0,95 rem (`:171`).
- Größen in Abschnitt und Karte: Label 0,75 rem (`:189`), Karten-Badge 0,7 rem (`:267`), Kartentext 0,9 rem (`:288`).
- Größen im Rechtsteil und Fuß: Rechtstext 0,88 rem (`:333`), Zwischentitel 0,82 rem (`:348`), Fußzeile 0,8 rem (`:369`).
- Zeilenhöhe: Grundwert 1,6 (`:42`), Rechtstext 1,8 (`:335`), Hauptüberschrift 1,15 (`:144`).
- Großbuchstaben mit Sperrung (0,06 em bis 0,1 em) kennzeichnen Labels und Badges (`:121-122`, `:191-192`, `:269-270`, `:351-352`).

## Abstände, Breiten, Breakpoints

- Einheit ist `rem`. Typische Schritte: 0,75 / 1,25 / 2 / 2,5 / 3 / 5 rem.
- Abschnitt: Innenabstand `5rem 2rem`, höchstens 900 px breit, zentriert (`:181-186`).
- Hero: volle Bildschirmhöhe, Innenabstand `6rem 2rem 4rem` (`:88`, `:94`). Untertitel höchstens 520 px (`:157`). Lichtkreis 700 × 700 px (`:105-106`).
- Produktraster: `repeat(auto-fit, minmax(280px, 1fr))`, Lücke 1,25 rem (`:206-210`).
- Rechtsraster: `repeat(auto-fit, minmax(300px, 1fr))`, Lücke 3 rem (`:317-321`).
- Karte: Innenabstand 2 rem (`:216`).
- Nav: fest oben, Innenabstand `1rem 2rem`, Hintergrund `rgba(10,12,16,.85)` mit `blur(12px)` (`:49-60`).
- Ein Breakpoint: `max-width: 600px` (`:383-390`). Dort schrumpfen die seitlichen Abstände auf 1,25 rem, und der Fuß stapelt sich.
- Bewegung: Übergänge 0,2 s (`:81`, `:175`, `:217`). Hover hebt Button und Karte um 1 bis 2 px an (`:178`, `:228`).

## Eckenradien

| Element | Radius | Beleg |
|---|---|---|
| Produktkarte `.product-card` | 16 px, Rahmen 1 px | `:214-215` |
| Symbolfläche `.card-icon` (in der Karte) | 12 px | `:251` |
| Button `.hero-cta` | 8 px | `:173` |
| Badges `.hero-badge`, `.card-badge` | 999 px (Pille) | `:117`, `:272` |
| Punkte im Badge | 50 % | `:130`, `:440` |

**Regel (allgemeine Designregel, interne Notiz):** Radien verschachtelter Elemente sind konzentrisch. Innen = außen minus Abstand, bei Rahmen auch die Rahmenbreite abziehen. Bei großem Abstand nie unter die Hälfte des Außenradius gehen.

**Einhaltung heute:** Die Symbolfläche sitzt 2 rem (32 px) tief in der Karte. Gerechnet: 16 − 32 − 1 ist kleiner als null, also gilt die Untergrenze 16 / 2 = 8 px. Rechnerisch sind es 8 px, die Seite nutzt 12 px (über der Untergrenze). Badges sind Pillen und fallen nicht unter die Regel. Andere verschachtelte Radien gibt es nicht.

## Bausteine

| Baustein | Klassen und Elemente | Beleg |
|---|---|---|
| Kopf | `nav`, `.nav-logo`, `.nav-links` | `:49-84`, `:396-403` |
| Hero | `.hero`, `.hero-badge`, `h1`, `.hero-sub`, `.hero-cta` | `:87-178`, `:406-419` |
| Button | `.hero-cta` (Türkis gefüllt, dunkle Schrift, Pfeil-SVG) | `:163-178`, `:413-418` |
| Abschnitt | `.section`, `.section-label`, `.section-title` | `:181-204` |
| Trenner | `hr.divider` | `:310-314`, `:421` |
| Produktkarte | `.product-card` (Link) und `.product-card.coming-soon` (ohne Link) | `:212-246`, `:430`, `:458` |
| Kartenteile | `.card-icon` (`.amber`), `.card-badge` (`.live`, `.soon`), `.card-title`, `.card-desc`, `.card-link`, `.card-link-muted` | `:248-307` |
| Rechtsteil | `.legal-grid`, `.legal-block` mit `h3`, `h4`, `p`, `address`, `a` | `:317-354`, `:485-713` |
| Fuß | `footer`, `.footer-links` | `:357-381`, `:717-724` |

Symbole sind Inline-SVG im Strichstil (Strich 1,8 bis 2, runde Enden), keine Bilddateien (`:415`, `:432`, `:460`).

## Regeln für Änderungen

Bestehende Abweichungen nur nach Freigabe ändern.

**Belegte Vorgaben:**
- Jeder Push auf `main` geht live (`CLAUDE.md`). Impressum und Datenschutzerklärung nur nach Freigabe ändern (`CLAUDE.md`).
- Neue Dateien, die nicht öffentlich sein sollen, in `.assetsignore` eintragen und nach dem Deploy auf 404 prüfen (`CLAUDE.md`).
- Echte Umlaute (ä, ö, ü, ß) im Text, gerade Anführungszeichen im Code (`CLAUDE.md`). Die Seite hat kein Übersetzungssystem.
- Die Datenschutzerklärung schließt Schriftanbieter und Analyse-Dienste aus (`index.html:630-641`). Externe Schriften, Skripte oder Bilder würden sie falsch machen.

**Empfehlungen, nicht entschieden:**
- Farben über die Variablen in `:root` nehmen, keine neuen festen Werte einführen.
- Neue Schriftgewichte erst als Datei in `fonts/` ablegen und in `fonts/README.md` belegen.
- Keine kleinere Schrift als heute (0,7 rem). Neuer Text erreicht mindestens 4,5:1 Kontrast (WCAG AA).
- `lang="de"` bleibt (`:2`). Bilder bekommen einen Alt-Text, schmückende SVGs `aria-hidden="true"`.

## Offen

- **F-008** (interner Backlog-Eintrag): Die Ausrichtung des ersten Bildschirms ist offen.
- **F-010** (interner Backlog-Eintrag): Ein gemeinsamer Auftritt mit Botly ist offen. Er baut auf F-008 auf.
- Zum Vergleich, ohne Wertung (Botly-Designregeln, intern): Botly nutzt Blau `#3b82f6` als Akzent und Systemschriften. Botly-Karten haben 12 px Radius, die kleinste Schrift ist 12 px. Türkis `#06b6d4` ist bei Botly nur eine wählbare Palettenfarbe.
- Diese Datei entscheidet nichts davon. Kommt eine Entscheidung, wird sie hier nachgetragen.

## Abweichungen im Ist-Stand (nicht behoben)

1. `--text-muted` erreicht auf dunklem Grund nur 4,05:1 bzw. 3,84:1 (Fußzeile, `:370`, `:375`).
2. Die Karte „Coming Soon“ dimmt mit `opacity: .7` alle Inhalte (`:232`). Text darin liegt zwischen 2,45:1 und 4,16:1.
3. Die Symbolfläche hat 12 px Radius. Rechnerisch sind es 8 px, die Seite nutzt 12 px (über der Untergrenze, siehe Eckenradien).
4. Feste Farben außerhalb von `:root`: `#10b981` und seine Fläche (`:276`, `:440`), `#0a0c10` (`:168`), Nav-Hintergrund (`:57`), Lichtkreis (`:107`), Verlauf `#ffffff`/`#9ca3af` (`:148`), SVG-Striche `#06b6d4` und `#f59e0b` (`:432`, `:435`, `:460`).
5. `--border-hover` ist definiert (`:27`), wird aber nirgends benutzt.
6. Zwei Inline-Styles: Punkt im Live-Badge (`:440`) und `strong` im Impressum (`:490`).
7. `strong` (`:490`) fordert Gewicht 700. DM Sans liegt nur von 300 bis 500 vor, der Browser fettet vermutlich künstlich (unverifiziert).
8. Überschriften springen von `h1` (`:408`) auf `h3` (`:489`). Die Abschnittstitel sind `div` statt `h2` (`:426`, `:483`).
9. Schmückende SVGs haben kein `aria-hidden` (`:415`, `:432`, `:451`, `:460`).
10. Die kleinste Schrift ist 0,7 rem = 11,2 px (`:267`).
11. Das Rechtsraster verlangt 300 px Spaltenbreite (`:319`). Bei 320 px Bildschirmbreite bleiben nach 2 × 1,25 rem Abstand nur 280 px. Die Seite scrollt dann vermutlich seitlich (gerechnet, im Browser unverifiziert).
