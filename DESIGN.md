# DESIGN.md — thymply.de (Ist-Stand)

Diese Datei beschreibt das bestehende Erscheinungsbild von thymply.de. Sie entwirft nichts Neues. Änderungen an der Seite sollen im selben Stil bleiben, auch wenn eine KI sie schreibt.

Stand: 2026-12-04, Quelle `index.html` (nach Commit `58d1671`, mit Barrierefreiheit und Speicherdauer, danach Kopfangaben, 404-Seite und Navigation am Handy aus F-009), `404.html`, `og-image.png`, `favicon.svg` und `fonts/`. Die Datei wird nicht ausgeliefert (`.assetsignore`).

## Zweck und Ton

Die Seite stellt die Firma Thymply und ihre Produkte vor und trägt Impressum und Datenschutzerklärung (`index.html:482-728`). Der Ton ist technisch, ruhig und dunkel: tiefschwarzer Grund, ein türkiser Akzent, viel Leerraum. Hero und Impressum sprechen in Wir-Form (`:431`, `:521`). Nur die Datenschutzerklärung duzt (`:594`, `:650`).

## Farben

Alle Grundfarben stehen als Variablen in `:root` (`index.html:37-49`).

| Name | Wert | Verwendung |
|---|---|---|
| `--bg` | `#0a0c10` | Seitenhintergrund (`:54`) |
| `--bg-card` | `#111318` | Produktkarte (`:229`) |
| `--bg-card-hover` | `#161921` | Produktkarte bei Hover (`:243`) |
| `--text` | `#f0f2f5` | Fließtext, Überschriften (`:55`, `:219`, `:331`) |
| `--text-dim` | `#9ca3af` | Nebentext: Nav-Links, Untertitel, Kartentext, Rechtstext (`:94`, `:172`, `:297`, `:336`) |
| `--text-muted` | `#7f8694` | Fußzeile (`:372`, `:377`). Bis 2026-12-04 `#6b7280`, angehoben für WCAG AA. |
| `--cyan` | `#06b6d4` | Akzent: Logo, Badge, Button, Labels, Links (`:82`, `:136`, `:183`, `:206`, `:304`, `:343`) |
| `--cyan-dim` | `rgba(6,182,212,.15)` | Badge- und Symbolfläche (`:131`, `:267`) |
| `--cyan-border` | `rgba(6,182,212,.3)` | Badge-Rahmen, Kartenrahmen bei Hover (`:132`, `:242`) |
| `--border` | `rgba(255,255,255,.07)` | Linien: Nav, Karte, Trenner, Fuß (`:75`, `:230`, `:314`, `:361`) |
| `--border-hover` | `rgba(255,255,255,.14)` | definiert, nirgends benutzt |
| (fest) `#10b981` | Grün | Status „Live“: Schrift und Punkt (`:285`, `:460`) |
| (fest) `rgba(16,185,129,.12)` | Grün, schwach | Fläche des Live-Badges (`:285`) |
| (fest) `#ffffff` → `#9ca3af` | Verlauf | Schrift der Hauptüberschrift (`:164`) |
| (fest) `rgba(10,12,16,.85)` | `--bg` mit 85 % | Hintergrund der Nav, mit Unschärfe (`:73`) |
| (fest) `rgba(6,182,212,.08)` | Türkis, schwach | Lichtkreis hinter dem Hero (`:123`) |

Die Variablen `--coming` und `--coming-dim` sind mit der Karte „Coming Soon“ entfallen.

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
| `--text-muted` auf `--bg` (Fußzeile) | 5,35 (vorher 4,05) | ja |
| `--text-muted` auf `--bg-card` (heute nicht benutzt) | 5,08 (vorher 3,84) | ja |
| `--text-muted` auf `--bg-card-hover` (heute nicht benutzt) | 4,80 (vorher 3,63) | ja |

## Schriften

Die Seite hostet alle Schriften selbst (`index.html:27-33`, F-005). Es gibt keine Verbindung zu Google (`index.html:635-640`).

| Familie | Gewichte | Einsatz | Größen |
|---|---|---|---|
| DM Sans | 300, 400, 500 (variable Datei, `font-weight: 300 500`, `:28-29`) | Grundschrift (`:56`) | 0,7 rem bis 1,2 rem |
| Sora | 600 (`:30-31`) | Logo, Hauptüberschrift, Kartentitel (`:79`, `:157`, `:288`) | 1,3 rem bis `clamp(3rem, 8vw, 6rem)` |
| Syne | 700 (`:32-33`) | Abschnittstitel, Überschriften im Rechtsteil (`:214`, `:326`) | 1,1 rem bis `clamp(1.6rem, 4vw, 2.2rem)` |

- Herkunft: Google Fonts, Subsets `latin` und `latin-ext`, abgerufen 2026-11-19 (`fonts/README.md:15-18`).
- Lizenz: SIL Open Font License 1.1 für alle drei, Lizenztexte liegen bei (`fonts/README.md:5-9`, `fonts/OFL-*.txt`).
- Größen im Kopf und Hero: Nav-Logo 1,4 rem (`:81`), Nav-Links 0,9 rem (`:96`), Badge 0,78 rem (`:135`).
- Am Handy: Nav-Links 0,85 rem bis 600 px (`:389`); bis 380 px Nav-Logo 1,25 rem und Nav-Links 0,8 rem (`:396-400`).
- Weitere Hero-Größen: Untertitel `clamp(1rem, 2vw, 1.2rem)` (`:171`), Button 0,95 rem (`:187`).
- Größen in Abschnitt und Karte: Label 0,75 rem (`:205`), Karten-Badge 0,7 rem (`:276`), Kartentext 0,9 rem (`:296`).
- Größen im Rechtsteil und Fuß: Rechtstext 0,88 rem (`:335`), Zwischentitel 0,82 rem (`:350`), Fußzeile 0,8 rem (`:371`).
- Zeilenhöhe: Grundwert 1,6 (`:58`), Rechtstext 1,8 (`:337`), Hauptüberschrift 1,15 (`:160`).
- Großbuchstaben mit Sperrung (0,06 em bis 0,1 em) kennzeichnen Labels und Badges (`:137-138`, `:207-208`, `:278-279`, `:353-354`).

## Überschriften und Gliederung

- Folge: `h1` „Thymply“ (`:429`) → `h2` Abschnittstitel (`:446`, `:484`) → `h3` Kartentitel und Rechtsblöcke (`:463`, `:490`, `:553`) → `h4` Zwischentitel im Rechtsteil.
- Die Abschnittstitel tragen weiter die Klasse `.section-title`, der Kartentitel `.card-title`. Ihr CSS legt Schrift, Gewicht, Größe und Abstand fest. Der Reset `* { margin: 0; padding: 0 }` (`:35`) nimmt die Standardabstände von `h2` und `h3`. Das Aussehen bleibt deshalb gleich.
- Der Hauptinhalt (Hero, Produkte, Rechtliches) steht in `<main>` (`:424-730`). Nav und Fuß liegen außerhalb.

## Abstände, Breiten, Breakpoints

- Einheit ist `rem`. Typische Schritte: 0,75 / 1,25 / 2 / 2,5 / 3 / 5 rem.
- Abschnitt: Innenabstand `5rem 2rem`, höchstens 900 px breit, zentriert (`:197-202`).
- Hero: volle Bildschirmhöhe, Innenabstand `6rem 2rem 4rem` (`:104`, `:110`). Untertitel höchstens 520 px (`:173`). Lichtkreis 700 × 700 px (`:121-122`).
- Produktraster: `repeat(auto-fit, minmax(280px, 1fr))`, Lücke 1,25 rem (`:222-226`).
- Rechtsraster: `repeat(auto-fit, minmax(300px, 1fr))`, Lücke 3 rem (`:319-323`).
- Karte: Innenabstand 2 rem (`:232`).
- Nav: fest oben, Innenabstand `1rem 2rem`, Hintergrund `rgba(10,12,16,.85)` mit `blur(12px)` (`:65-76`).
- Breakpoint `max-width: 600px` (`:385-394`): Die seitlichen Abstände schrumpfen auf 1,25 rem, und der Fuß stapelt sich. Zwischen Logo und Navigation stehen mindestens 0,75 rem (`:387`). Reicht die Breite nicht, rutscht die Navigation in eine zweite Zeile (`flex-wrap`, ab etwa 360 px abwärts).
- Breakpoint `max-width: 380px` (`:396-400`): Logo und Nav-Links werden kleiner, damit die Navigation bei 360 px noch in eine Zeile passt.

## Bewegung

- Übergänge 0,2 s (`:97`, `:191`, `:233`, `:254`). Hover hebt Button und Karte um 1 bis 2 px an (`:194`, `:244`).
- Der Punkt im Hero-Badge pulsiert endlos (`:143-154`).
- `@media (prefers-reduced-motion: reduce)` (`:403-409`) schaltet alle Animationen und Übergänge ab, auch den Puls, und setzt das weiche Scrollen auf `auto`. Neue Bewegung muss dort mit abgeschaltet sein.

## Eckenradien

| Element | Radius | Beleg |
|---|---|---|
| Produktkarte `.product-card` | 16 px, Rahmen 1 px | `:230-231` |
| Symbolfläche `.card-icon` (in der Karte) | 12 px | `:262` |
| Button `.hero-cta` | 8 px | `:189` |
| Badges `.hero-badge`, `.card-badge` | 999 px (Pille) | `:133`, `:281` |
| Punkte im Badge | 50 % | `:146`, `:460` |

**Regel (allgemeine Designregel, interne Notiz):** Radien verschachtelter Elemente sind konzentrisch. Innen = außen minus Abstand, bei Rahmen auch die Rahmenbreite abziehen. Bei großem Abstand nie unter die Hälfte des Außenradius gehen.

**Einhaltung heute:** Die Symbolfläche sitzt 2 rem (32 px) tief in der Karte. Gerechnet: 16 − 32 − 1 ist kleiner als null, also gilt die Untergrenze 16 / 2 = 8 px. Rechnerisch sind es 8 px, die Seite nutzt 12 px (über der Untergrenze). Badges sind Pillen und fallen nicht unter die Regel. Andere verschachtelte Radien gibt es nicht.

## Bausteine

| Baustein | Klassen und Elemente | Beleg |
|---|---|---|
| Kopf | `nav`, `.nav-logo`, `.nav-links` | `:65-100`, `:415-422` |
| Hauptinhalt | `main` um Hero, Produkte und Rechtliches | `:424`, `:730` |
| Hero | `.hero`, `.hero-badge`, `h1`, `.hero-sub`, `.hero-cta` | `:103-194`, `:427-439` |
| Button | `.hero-cta` (Türkis gefüllt, dunkle Schrift, Pfeil-SVG) | `:179-194`, `:433-438` |
| Abschnitt | `.section`, `.section-label`, `h2.section-title` | `:197-220`, `:446`, `:484` |
| Trenner | `hr.divider` | `:312-316`, `:441`, `:479` |
| Produktkarte | `.product-card` (Link) | `:228-257`, `:450` |
| Kartenteile | `.card-icon`, `.card-badge` (`.live`), `h3.card-title`, `.card-desc`, `.card-link` | `:259-309` |
| Rechtsteil | `.legal-grid`, `.legal-block` mit `h3`, `h4`, `p`, `address`, `a` | `:319-356`, `:486-734` |
| Fuß | `footer`, `.footer-links` | `:359-383`, `:733-740` |
| Kopfangaben | `link rel="canonical"` auf `https://thymply.de/`, Favicon, OG- und Twitter-Tags mit Titel, Beschreibung und Bild | `:8-25` |
| 404-Seite | eigene Datei `404.html`: Logo, `h1` „404“ im Verlauf der Hauptüberschrift, ein Satz, Button „Zur Startseite“, Fuß mit Impressum und Datenschutz; `noindex`, gleiche Farben und Schriften, alle Pfade absolut | `404.html` |
| OG-Bild | `og-image.png`, 1200 × 630 px: Grund `--bg`, Lichtkreis, Schriftzug „Thymply“ in Sora 600 mit Verlauf, Untertitel „Smarte Tools für Streamer“ in DM Sans 300 (`--text-dim`), „thymply.de“ in Türkis, türkise Linie unten | `og-image.png` |
| Favicon | `favicon.svg`: abgerundetes Quadrat in `--bg`, türkises „T“ im Strichstil (Strich 3,5, runde Enden) | `favicon.svg` |

Symbole sind Inline-SVG im Strichstil (Strich 1,8 bis 2, runde Enden), keine Bilddateien. Sie sind schmückend und tragen `aria-hidden="true"` und `focusable="false"` (`:435`, `:452`, `:471`).

## Dateien und Auslieferung

| Datei | Zweck | öffentlich |
|---|---|---|
| `index.html` | die Seite | ja |
| `404.html` | Antwort mit Status 404 für unbekannte Adressen (über `not_found_handling = "404-page"` in `wrangler.jsonc`) | ja |
| `og-image.png`, `favicon.svg` | Vorschaubild beim Teilen, Symbol im Browser-Tab | ja |
| `robots.txt`, `sitemap.xml` | Hinweise für Suchmaschinen, Sitemap nur mit `https://thymply.de/` | ja |
| `fonts/` | Schriften mit Lizenzen | ja |
| `_headers` | Sicherheits-Header für alle Antworten | nein, wird ausgewertet |
| `_redirects` | `/impressum` und `/datenschutz` mit 301 auf die Anker der Startseite | nein, wird ausgewertet |
| `wrangler.jsonc` | Auslieferung über Workers mit Static Assets | nein (`.assetsignore`) |
| `CLAUDE.md`, `DESIGN.md` | Arbeitsnotizen | nein (`.assetsignore`) |

Das OG-Bild ist mit einem Headless-Browser aus einer kleinen HTML-Datei mit den Schriften aus `fonts/` gerendert. Ändert sich der Auftritt, wird es auf demselben Weg neu erzeugt.

## Regeln für Änderungen

Bestehende Abweichungen nur nach Freigabe ändern.

**Belegte Vorgaben:**
- Jeder Push auf `main` geht live (`CLAUDE.md`). Impressum und Datenschutzerklärung nur nach Freigabe ändern (`CLAUDE.md`).
- Neue Dateien, die nicht öffentlich sein sollen, in `.assetsignore` eintragen und nach dem Deploy auf 404 prüfen (`CLAUDE.md`).
- Echte Umlaute (ä, ö, ü, ß) im Text, gerade Anführungszeichen im Code (`CLAUDE.md`). Die Seite hat kein Übersetzungssystem.
- Die Datenschutzerklärung schließt Schriftanbieter und Analyse-Dienste aus (`index.html:635-646`). Externe Schriften, Skripte oder Bilder würden sie falsch machen.

**Empfehlungen, nicht entschieden:**
- Farben über die Variablen in `:root` nehmen, keine neuen festen Werte einführen.
- Neue Schriftgewichte erst als Datei in `fonts/` ablegen und in `fonts/README.md` belegen.
- Keine kleinere Schrift als heute (0,7 rem). Neuer Text erreicht mindestens 4,5:1 Kontrast (WCAG AA).
- `lang="de"` bleibt (`:2`). Bilder bekommen einen Alt-Text, schmückende SVGs `aria-hidden="true"` und `focusable="false"`.
- Überschriften bleiben in der Folge `h1` → `h2` → `h3` → `h4`. Neue Bewegung respektiert `prefers-reduced-motion`.

## Offen

- **F-008** (interner Backlog-Eintrag): Die Ausrichtung des ersten Bildschirms ist offen.
- **F-010** (interner Backlog-Eintrag): Ein gemeinsamer Auftritt mit Botly ist offen. Er baut auf F-008 auf.
- Zum Vergleich, ohne Wertung (Botly-Designregeln, intern): Botly nutzt Blau `#3b82f6` als Akzent und Systemschriften. Botly-Karten haben 12 px Radius, die kleinste Schrift ist 12 px. Türkis `#06b6d4` ist bei Botly nur eine wählbare Palettenfarbe.
- Diese Datei entscheidet nichts davon. Kommt eine Entscheidung, wird sie hier nachgetragen.

## Abweichungen im Ist-Stand (nicht behoben)

1. Die Symbolfläche hat 12 px Radius. Rechnerisch sind es 8 px, die Seite nutzt 12 px (über der Untergrenze, siehe Eckenradien).
2. Feste Farben außerhalb von `:root`: `#10b981` und seine Fläche (`:285`, `:460`), `#0a0c10` (`:184`), Nav-Hintergrund (`:73`), Lichtkreis (`:123`), Verlauf `#ffffff`/`#9ca3af` (`:164`), SVG-Strich und -Füllung `#06b6d4` (`:452`, `:455`).
3. `--border-hover` ist definiert (`:45`), wird aber nirgends benutzt.
4. Zwei Inline-Styles: Punkt im Live-Badge (`:460`) und `strong` im Impressum (`:491`).
5. `strong` (`:491`) fordert Gewicht 700. DM Sans liegt nur von 300 bis 500 vor, der Browser fettet vermutlich künstlich (unverifiziert). Diese Datei legt kein Gewicht für `strong` fest, deshalb bleibt es offen.
6. Die kleinste Schrift ist 0,7 rem = 11,2 px (`:276`).
7. Das Rechtsraster verlangt 300 px Spaltenbreite (`:321`). Im Browser bei 320 px gemessen (2026-12-04): kein seitliches Scrollen (scrollWidth 320).
8. `#datenschutz` hat `scroll-margin-top: 6rem` (`:51`), damit die Überschrift nach dem Sprung nicht unter der festen Navigation liegt.

## Behoben am 2026-12-04

- Kontrast: `--text-muted` von `#6b7280` auf `#7f8694` angehoben. Die Fußzeile erreicht 5,35:1 statt 4,05:1.
- Karte „Coming Soon“: Die Karte ist entfernt, ihre CSS-Reste ebenfalls (`.coming-soon`, `--coming`, `--coming-dim`, `.card-icon.amber`, `.card-badge.soon`, `.card-link-muted`).
- Überschriften: Die Abschnittstitel sind `h2`, der Kartentitel ist `h3`. Die Folge springt nicht mehr von `h1` auf `h3`.
- `<main>` umschließt den Hauptinhalt.
- `prefers-reduced-motion` schaltet Animationen und Übergänge ab.
- Schmückende SVGs tragen `aria-hidden="true"` und `focusable="false"`.
