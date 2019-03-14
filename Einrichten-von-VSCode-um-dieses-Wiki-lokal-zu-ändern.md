# Einrichten von VSCode um dieses Wiki lokal zu ändern

## Vorraussetzungen

- [VSCode](https://code.visualstudio.com/) (für alle gängigen Betriebssystem verfügbar)
- git ([für Windows](https://gitforwindows.org/))

## Vorbereitungen

- VSCode herunterladen und einrichten
- Starten, Erweiterungen. Installieren: Markdown All in One und markdownlint

## Wiki clonen

- In einem passenden Ordner mit TortoiseGit: Klone ein Repository mit dem Namen des Hauptrepositories + endend auf `.wiki.git` (also hier https://gitlab.com/acdh-oeaw/japan-bibliographie/japan-bibliographie.wiki.git)
- In VSCode `Ctrl+Shift+P` -> eintippen `Git: Clone` -> URL: https://gitlab.com/acdh-oeaw/japan-bibliographie/japan-bibliographie.wiki.git, ein Verzeichnis wird abgefragt.

## Dateien bearbeiten

- Verlinkt wird mit den Dateinamen ohne Endung `.md`
- Verzeihnisse können erstellt werden
- Die oben erwähnten Erweiterungen enthalten auch eine Vorschau `Ctrl+Shift+V`

## Änderungen publizieren

Mit commit und push werden die Änderungen im Wiki auf GitLab angezeigt.

## Auf GitHub umziehen

Das `...wiki.git` Repository sollte sich genau so auch auf GitHub.com einspielen lassen und dort das Wiki befüllen.