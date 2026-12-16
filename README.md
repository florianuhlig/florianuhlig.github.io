# florianuhlig.github.io

Quellcode meiner persönlichen Website, gehostet mit GitHub Pages.

🌐 **Live:** https://florianuhlig.github.io

## Aufbau

Die Seite wird mit [Jekyll](https://jekyllrb.com/) und dem Theme Cayman gebaut.
Bei jedem Push auf `main` baut und veröffentlicht GitHub Pages die Seite automatisch.
Mein Blog und die Hauptseite liegen auf [fuhlig.de](https://fuhlig.de).

```
.
├── _config.yml          # Titel, Beschreibung, Theme, Navigation
├── _layouts/default.html# eigenes Layout (Header mit Navigation, Footer)
├── index.md             # Startseite
├── ueber-mich.md        # Über mich
├── 404.md               # Fehlerseite
└── assets/css/          # eigene Style-Anpassungen
```

## Lokal entwickeln

Voraussetzung: Ruby und Bundler.

```bash
git clone https://github.com/florianuhlig/florianuhlig.github.io.git
cd florianuhlig.github.io
bundle init
bundle add github-pages --group jekyll_plugins
bundle add webrick
bundle exec jekyll serve
```

Die Seite läuft dann unter http://localhost:4000 und lädt Änderungen automatisch neu.

## Inhalte ändern

- **Startseite:** `index.md` bearbeiten
- **Neue Seite:** z. B. `about.md` mit Front Matter anlegen:

  ```markdown
  ---
  layout: default
  title: Über mich
  ---

  Inhalt …
  ```

- **Theme, Metadaten & Navigation:** `_config.yml` (Menüpunkte unter `nav:`)

Änderungen committen und pushen – nach ein bis zwei Minuten sind sie live.
Den Status siehst du im Tab **Actions**.

## Lizenz

Inhalte © Florian Uhlig. Code darf gern als Vorlage genutzt werden.
