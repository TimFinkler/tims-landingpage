# tims-landingpage

Statische One-Page-Website für Tim Finkler – GenAI Entwickler & Berater, Köln.
Kein Build-Schritt, kein Framework: HTML, CSS und ein paar Zeilen JavaScript.

## Dateien

```
index.html          Startseite (CSS und JS inline)
CNAME               die eigene Domain – GitHub Pages liest diese Datei
.nojekyll           schaltet die Jekyll-Verarbeitung ab, die hier nichts zu tun hat
impressum.html      Impressum – Platzhalter müssen vor dem Livegang ausgefüllt werden
datenschutz.html    Datenschutzerklärung – ebenso
favicon.svg         Monogramm TF
assets/img/         Fotos (optimiert, EXIF-Daten entfernt)
  tim-cutout.webp   freigestelltes Porträt für den Hero-Bereich
  tim-portrait.jpg  Originalfoto, dient als Vorschaubild beim Teilen (og:image)
  tim-robot-1.jpg   Palettieranlage – große Projektkarte
  tim-robot-2.jpg   Handbediengerät – Abschnitt „Über mich"
assets/img/proj/    Platzhaltergrafiken für Projekte ohne Foto (SVG)
```

## Lokal ansehen

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Veröffentlichen (GitHub Pages + Domain bei INWX)

Die Domain `tim-finkler.de` ist bereits überall im Code eingetragen – in
`index.html`, `robots.txt`, `sitemap.xml` und in der Datei `CNAME`, die GitHub
Pages für eine eigene Domain braucht. Es ist nichts mehr zu ersetzen.

Die Reihenfolge ist wichtig: erst GitHub, dann DNS. GitHub zeigt dir nach
Schritt 3 genau die Einträge an, die bei INWX hinterlegt werden müssen.

1. **Code nach `main` bringen.** GitHub Pages liefert standardmäßig von `main`,
   und dort liegt bisher nur der leere erste Commit.
2. **Pages einschalten.** Repository → Settings → Pages → Source:
   *Deploy from a branch* → Branch `main`, Ordner `/ (root)` → Save.
   Nach ein bis zwei Minuten läuft die Seite unter
   `https://timfinkler.github.io/tims-landingpage/`. Kurz prüfen, ob alles
   angezeigt wird – alle Pfade im Projekt sind relativ, der Unterordner stört
   also nicht.
3. **Eigene Domain eintragen.** Gleiche Seite → *Custom domain* →
   `tim-finkler.de` → Save. **Jetzt zeigt GitHub die benötigten DNS-Einträge an.
   Diese Werte verwenden, keine aus einer Anleitung abgeschriebenen.** GitHub
   ändert seine Adressen gelegentlich, und ein veralteter Eintrag führt zu einer
   Seite, die einfach nicht lädt.
4. **DNS bei INWX setzen.** Kundenkonto → Domain `tim-finkler.de` → Nameserver
   bzw. DNS-Einträge. Diese Werte stammen aus GitHubs eigener Dokumentation
   (Stand Dezember 2026) – im Zweifel dort gegenprüfen:

   | Typ | Hostname | Wert |
   | --- | --- | --- |
   | A | leer oder `@` | `185.199.108.153` |
   | A | leer oder `@` | `185.199.109.153` |
   | A | leer oder `@` | `185.199.110.153` |
   | A | leer oder `@` | `185.199.111.153` |
   | CNAME | `www` | `timfinkler.github.io.` |

   Optional zusätzlich für IPv6, jeweils Typ AAAA auf denselben Hostnamen:
   `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`,
   `2606:50c0:8003::153`

   Falls INWX in der Typ-Auswahl **ALIAS** oder **ANAME** anbietet, geht es auch
   einfacher: ein einziger ALIAS-Eintrag auf dem Hostnamen ohne Präfix, der auf
   `timfinkler.github.io.` zeigt, ersetzt alle vier A-Einträge – und bleibt
   gültig, falls GitHub die IP-Adressen irgendwann ändert.

   Bestehende A-, AAAA- oder CNAME-Einträge für dieselben Hostnamen vorher
   löschen, sonst widersprechen sie sich. Eine eventuell aktive Weiterleitung
   oder Parkseite bei INWX ebenfalls abschalten.

5. **Warten und HTTPS anschalten.** Die DNS-Prüfung in den Pages-Einstellungen
   wird grün, sobald die Einträge sichtbar sind – meist Minuten, im Extremfall
   24 Stunden. Danach *Enforce HTTPS* anhaken; das Zertifikat stellt GitHub
   kostenlos aus, das dauert noch einmal bis zu einer Stunde.
6. **Bei Google anmelden.** [Search Console](https://search.google.com/search-console)
   → Property `tim-finkler.de` anlegen → Sitemap `sitemap.xml` einreichen.

### Wenn du dir die A-Einträge sparen willst

Alternative: `www.tim-finkler.de` als Hauptadresse nehmen (nur ein
CNAME-Eintrag, der sich nie ändert) und bei INWX eine Weiterleitung von
`tim-finkler.de` auf `www` einrichten. Dann in `index.html` die vier Adressen
unter „DOMAIN EINTRAGEN“, in `robots.txt`, in `sitemap.xml` und in `CNAME`
jeweils `www.` voranstellen – sonst verweist die Seite Google auf die falsche
Variante.

### Spätere Änderungen

Jeder Push nach `main` geht automatisch live, meist in unter einer Minute.

## Projektbilder ersetzen

Vier Projekte haben noch kein echtes Bild und zeigen stattdessen eine abstrakte
SVG-Grafik aus `assets/img/proj/`. Die Karten tragen deshalb oben links den
Hinweis **Platzhaltergrafik**.

So wird aus einem Platzhalter ein echtes Bild:

1. Foto oder Screenshot nach `assets/img/` legen, Querformat etwa 16:10.
2. In `index.html` im Abschnitt `#projekte` den `src` der Karte austauschen,
   `width`/`height` auf die echten Maße setzen und den `alt`-Text anpassen.
3. Die Klasse `is-placeholder` am umgebenden `<div class="project-figure">`
   entfernen – damit verschwindet der Hinweis.

Bei NRW.Genius und der BMDS-Plattform vorher klären, ob Screenshots überhaupt
nach außen dürfen. Im Zweifel bleibt die abstrakte Grafik stehen; sie behauptet
bewusst nicht, ein Abbild der echten Oberfläche zu sein.

## Noch auszufüllen

In `index.html` stehen zwei sichtbare Platzhalter im Kupferrahmen (CSS-Klasse
`todo`). Sie fallen absichtlich auf und müssen raus, bevor der Stand nach `main`
geht:

| Stelle | Was fehlt |
| --- | --- |
| Projektkarte Logolike | ein bis zwei Sätze: was es war, deine Rolle, Ergebnis |
| Projektkarte Greenwayfoods | dasselbe |
| Abschnitt „Über mich", Chip Marathon | Jahr und Zeit |

Zum Suchen: `grep -n 'class="todo"' index.html`

## Vor dem Livegang erledigen

1. **Impressum und Datenschutz ausfüllen.** In beiden Dateien stehen Platzhalter in eckigen Klammern (Anschrift, Hosting-Anbieter, Löschfrist). Für ein Impressum ist in Deutschland eine ladungsfähige Anschrift vorgeschrieben.
2. **Entscheiden, ob die Telefonnummer öffentlich stehen soll.** Sie steht in `index.html` im Abschnitt `#kontakt` und in beiden Rechtsseiten.
3. **Optional: Google Fonts lokal einbinden.** Dann werden keine IP-Adressen an Google übertragen und der Abschnitt „Schriftarten" in der Datenschutzerklärung entfällt. Dazu die Schriften Archivo, IBM Plex Sans und IBM Plex Mono herunterladen, unter `assets/fonts/` ablegen, per `@font-face` einbinden und den `<link>` auf fonts.googleapis.com entfernen.
4. **Optional: LinkedIn / GitHub verlinken**, im Kontaktblock in `index.html`.
   Die Profil-Adressen gehören zusätzlich in `sameAs` in den strukturierten
   Daten – damit verknüpft Google die Profile mit dieser Seite.

## Auffindbarkeit bei Google

Die Seite ist auf die Suche nach dem Namen „Tim Finkler“ ausgelegt, nicht auf
umkämpfte Begriffe wie „KI-Beratung“. Dafür steckt drin:

| Element | Zweck |
| --- | --- |
| `<title>` und Meta-Beschreibung | das, was im Suchergebnis steht |
| Strukturierte Daten (JSON-LD, Schema.org `Person`) | Google versteht die Seite als Personenprofil: Name, Rolle, Arbeitgeber, Hochschulen, Themen, Sprachen |
| `canonical` | legt die eine gültige Adresse fest, verhindert Doppelungen mit/ohne `www` |
| Open Graph und Twitter Cards | Vorschaubild und Text beim Teilen in LinkedIn, WhatsApp, Slack |
| `robots.txt` und `sitemap.xml` | zeigen Suchmaschinen, was es gibt |
| eine `<h1>`, saubere `<h2>`-Gliederung, Alternativtexte an allen Bildern | macht den Inhalt maschinenlesbar |

Impressum und Datenschutz stehen bewusst auf `noindex` – sie sollen nicht in
den Suchergebnissen auftauchen.

Nach dem Livegang: Seite in der
[Google Search Console](https://search.google.com/search-console) anmelden und
die Sitemap einreichen. Das ist der schnellste Weg in den Index. Die
strukturierten Daten lassen sich mit dem
[Rich Results Test](https://search.google.com/test/rich-results) prüfen.

Die Telefonnummer steht bewusst **nicht** in den strukturierten Daten – das ist
der Teil, den automatische Scraper zuerst auslesen. Auf der Seite selbst und im
Impressum steht sie weiterhin.

## Das freigestellte Porträt

`tim-cutout.webp` ist das Hero-Bild ohne Hintergrund: per Segmentierungsmodell
(U²-Net, Variante für Personen) aus dem Originalfoto gelöst, Kante um rund einen
Pixel eingezogen, damit kein heller Saum bleibt, und unten weich ausgeblendet –
dadurch taucht das Motiv aus dem Dunkel auf, statt abgeschnitten zu wirken.
Schatten und Lichtkranz entstehen in CSS über `drop-shadow` und folgen deshalb
automatisch der Silhouette.

Für ein neues Foto: freistellen (jedes Werkzeug, das transparentes PNG/WebP
ausgibt), unten ausblenden, als WebP mit Transparenz speichern und die Datei
ersetzen. Die Maße im `<img>` (`width`/`height`) anpassen, sonst springt das
Layout beim Laden.

Das Hero-Bild wird **nur als WebP** ausgeliefert. Alle Browser ab etwa 2020
können das; wer ältere unterstützen muss, legt zusätzlich ein PNG daneben und
baut ein `<picture>`-Element darum.

## Inhalte ändern

Alles steht direkt in `index.html`. Die Farben, Schriften und Abstände sind oben im `<style>` als Custom Properties im `:root`-Block definiert – dort ändern, und es greift auf der ganzen Seite.

| Variable | Bedeutung |
| --- | --- |
| `--accent` / `--accent-ink` | Kupfer, der Akzentton |
| `--teal` / `--teal-ink` | Petrol, der zweite Ton |
| `--ink`, `--muted` | Text |
| `--bg`, `--surface`, `--line` | Flächen und Linien |

Die Startseite ist bewusst **nur dunkel** – die Lichtstimmung trägt das Design. Impressum und Datenschutz folgen dagegen der Systemeinstellung.

Ein Hinweis zu den Fotos: Sie liegen unter einem sehr dunklen Hintergrund und
vertragen deshalb **keine** zusätzliche Abdunklung per `filter: brightness()`.
Die Verläufe über den Bildern (`.project-media::after`, `.about-figure::after`)
dunkeln nur dort ab, wo Text darüber oder daneben steht. Wer daran dreht, prüft
am besten gegen das Originalfoto, ob vom Motiv noch etwas zu sehen ist.

## Bewegung

Alles Animierte sitzt im `<script>` ganz unten und respektiert `prefers-reduced-motion`:

| Element | Was passiert |
| --- | --- |
| Intro | Porträt, Chips, Headline und Buttons kommen gestaffelt herein |
| Lichter (`.orb`) | driften langsam im Hintergrund |
| Zeiger | weicher Lichtschein folgt der Maus, Porträt bewegt sich leicht mit |
| Karten | Schimmer folgt dem Zeiger über die Karte |
| Buttons `.magnetic` | ziehen den Zeiger leicht an |
| Zeitstrahl | die Linie im Werdegang füllt sich beim Scrollen |
| Abschnitte `.reveal` | blenden beim Scrollen ein (Sicherheitsnetz: nach 2,5 s sind sie in jedem Fall sichtbar) |
| Fortschrittsbalken | oben am Rand, zeigt die Scroll-Position |

Wer es ruhiger mag: Im Markup die Klasse `reveal` entfernen, oder im `<style>` den Block unter `@media (prefers-reduced-motion: no-preference)` löschen.
