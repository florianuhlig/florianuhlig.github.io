# florianuhlig.github.io

Quellcode meiner persönlichen Website, gehostet mit GitHub Pages.

🌐 **Live:** https://florianuhlig.github.io

## Aufbau

Die Seite wird mit [Jekyll](https://jekyllrb.com/) gebaut. Bei jedem Push auf `main`
baut und veröffentlicht der GitHub-Actions-Workflow
[`.github/workflows/jekyll-gh-pages.yml`](.github/workflows/jekyll-gh-pages.yml)
die Seite automatisch.

```
.
├── _config.yml          # Titel, Beschreibung, Theme
├── index.md             # Startseite
├── assets/css/          # eigene Style-Anpassungen
└── .github/workflows/   # Build & Deployment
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

- **Theme & Metadaten:** `_config.yml`

Änderungen committen und pushen – nach ein bis zwei Minuten sind sie live.
Den Status siehst du im Tab **Actions**.

## Lizenz

Inhalte © Florian Uhlig. Code darf gern als Vorlage genutzt werden.
