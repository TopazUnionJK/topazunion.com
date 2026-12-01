# topazunion.com

Statische Website auf GitHub Pages (Jekyll). Texte und Bilder stehen nicht im HTML, sondern in zwei Datendateien:

- `_data/de.yml` – deutsche Seite inklusive Impressum und Datenschutz
- `_data/en.yml` – englische Seite
- `img/` – Spielebilder

Das Seitengerüst liegt in `_layouts/home.html`, das CSS in `_includes/style.css`.

## Inhalte bearbeiten mit Pages CMS

1. https://app.pagescms.org öffnen und mit dem GitHub-Konto **TopazUnionJK** anmelden.
2. Beim ersten Mal die Pages-CMS-GitHub-App installieren und Zugriff auf das Repo `topazunion.com` erlauben.
3. Repo `TopazUnionJK/topazunion.com`, Branch `main` öffnen.
4. Links „Website Deutsch“ oder „Website Englisch“ wählen, ändern, **Speichern**.

Jedes Speichern ist ein Commit auf `main`. GitHub Pages baut die Seite danach neu; nach etwa einer Minute ist die Änderung auf topazunion.com sichtbar.

Hinweise:

- In Haupttext, Zusatztext und Aufzählungspunkten gehen `**fett**` und `[Linktext](https://…)`.
- Bilder lädt man im Bildfeld hoch, sie landen in `img/`. Deutsche und englische Seite haben eigene Einträge; ein neues Bild also in beiden eintragen.
- „Etikett orange hervorheben“ laut CI nur bei einem Spiel pro Seite verwenden.
- Bilder für „In Planung“ werden auf 4:3 zugeschnitten; mit „Bildausschnitt“ lässt sich wählen, welcher Teil sichtbar bleibt.
- Die Editor-Felder sind in `.pages.yml` festgelegt.

## Lokal ansehen

Mit installiertem Jekyll: `jekyll serve` im Ordner, dann http://localhost:4000.
