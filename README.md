# Spatzen Wiki

Hier sammelt die Nachwuchsforschungsgruppe Spatzen Wissen rund um digitale Gebäudezwillinge.

## Wissen ergänzen

Für neue Begriffe oder Korrekturen genügt der Browser. Du bearbeitest direkt auf GitHub eine Markdown-Datei und brauchst dafür keine IDE, keine lokale Kopie und keine Kenntnisse in CSS oder HTML.

1. Melde dich auf GitHub an und öffne das [Repository NFG-Spatzen/wiki](https://github.com/NFG-Spatzen/wiki). Gehe im Tab **Code** zum Ordner **wissensdatenbank** und öffne **index.md**.
2. Klicke oben rechts an der Datei auf das Stiftsymbol (**Edit this file**).
3. Ergänze einen vorhandenen Eintrag, indem du etwa `TODO` durch eine kurze Erklärung ersetzt. Für einen neuen Begriff fügst du eine Zeile an der alphabetisch passenden Stelle ein. Die senkrechten Striche markieren die Spalten.

   ```markdown
   | Georeferenzierung | Ordnet Daten einem Ort in einem räumlichen Bezugssystem zu. |
   ```

4. Wähle **Preview** und prüfe, ob die Beschreibung in der richtigen Spalte steht.
5. Wähle **Commit changes…**, gib eine kurze Nachricht ein, etwa `Begriff Georeferenzierung ergänzen`, und bestätige. "Commit directly to the main branch" kannst du ausgewählt lassen.

[GitHub-Anleitung zum Bearbeiten von Dateien im Browser](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

## Technische Entwicklung des Wikis (für Mathias & Selina)

Wenn du das Layout, die Navigation oder die Konfiguration ändern möchtest, entwickle das Wiki lokal. Es nutzt Jekyll mit dem Theme Minima. Du brauchst Git, Ruby (lokal mit Ruby 3.4 getestet) und Bundler.

1. Klone das Repository und installiere die Abhängigkeiten. Wenn du bereits eine lokale Kopie hast, öffne stattdessen deren Ordner und beginne bei `bundle install`.

   ```bash
   git clone https://github.com/NFG-Spatzen/wiki.git
   cd wiki
   bundle install
   bundle exec jekyll serve
   ```

2. Öffne den Projektordner in deiner IDE und rufe die im Terminal angezeigte Adresse im Browser auf, normalerweise `http://localhost:4000`. Nach Änderungen an `_config.yml` startest du Jekyll neu.
3. Bearbeite die Datei, die zu deiner Änderung gehört.

   | Datei oder Ordner | Inhalt |
   | --- | --- |
   | [`index.md`](index.md) | Text und Links der Startseite. Die Zeile `{: .startseite-links}` verbindet die Markdown-Liste mit dem Kachel-Layout. |
   | [`assets/startseite.css`](assets/startseite.css) | Gestaltung der Startseite |
   | [`_includes/`](_includes/) | Gemeinsame Kopfzeile mit Logo sowie Einbindung von Favicon und Stylesheets |
   | [`_config.yml`](_config.yml) | Jekyll-Konfiguration |

4. Prüfe deine Änderung im Browser und führe im Projektordner `bundle exec jekyll build` aus. Committe die geprüften Änderungen in deiner IDE oder mit Git, pushe deinen Branch zu GitHub. Falls GitHub Pages eingerichtet ist, findest du die Veröffentlichungsquelle im Repository unter **Settings → Pages**.
