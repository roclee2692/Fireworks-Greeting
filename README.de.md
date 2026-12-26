🌐 **Language / Sprache**: [中文](README.md) | [English](README.en.md) | Deutsch

# 🎆 Neujahrsgruß mit Feuerwerk

Ein interaktiver Neujahrsgruß aus HTML, CSS und JavaScript. Durch einen Klick auf die Canvas-Fläche wird ein buntes Feuerwerk ausgelöst.

## 🎆 Funktionen

- Farbige Feuerwerkspartikel (50 pro Klick auf die Canvas-Fläche) und wechselnde Textfarben
- Chinesische und englische Oberfläche; standardmäßig Chinesisch
- Anpassung von Layout, Schriftgrößen, Canvas-Größe und unterem Abstand an die Fensterbreite
- Eine einzelne HTML-Datei ohne Build-Schritt, Backend oder externe Laufzeitabhängigkeiten

## 🚀 Online ausprobieren

- **GitHub Pages**: [Feuerwerksgruß öffnen](https://roclee2692.github.io/Fireworks-Greeting/).
- Bei dieser Dokumentationsprüfung zeigte die Seite den Jahresgruß in beiden Sprachen. In Chrome auf dem Desktop wurden Sprachwechsel und Feuerwerk durch einen Canvas-Klick beobachtet. Andere Geräte, Browser und der genaue veröffentlichte Commit wurden nicht geprüft.

### 📜 Bereitstellungshistorie

- Das ursprüngliche README dokumentiert eine Cloudflare-Pages-Bereitstellung am 4. Juni 2025 (historische URL: https://97842b04.project-29i.pages.dev).
- Die ursprüngliche eigene Domain `roclee9999.us.kg` wurde als abgelaufen beschrieben. Beide historischen Adressen wurden nicht erneut geprüft; ihre heutige Verfügbarkeit ist unbekannt.

## 📝 Nutzung

1. [index.html](index.html) direkt in einem Browser mit Canvas-Unterstützung öffnen oder die Online-Seite besuchen.
2. Auf die schwarze Canvas-Fläche klicken, um Feuerwerk auszulösen.
3. Oben 中文 oder English für den Sprachwechsel auswählen.

## 📱 Responsives Layout

| Fensterbreite | Canvas-Titel | Canvas-Hinweis |
| --- | ---: | ---: |
| ≤ 480 px | 36 px | 18 px |
| 481–768 px | 48 px | 24 px |
| > 768 px | 72 px | 36 px |

Bis einschließlich 768 px werden die Kopfelemente vertikal angeordnet. Beim Ändern der Fenstergröße wird die Canvas-Größe neu berechnet. Responsive Regeln sind vorhanden, garantieren aber keine identische Darstellung auf allen Geräten oder bei unterschiedlichen Browser-Werkzeugleisten.

## 🛠️ Technik

HTML5 · CSS3 · JavaScript · Canvas 2D API

## 📦 Bereitstellung

Der [GitHub-Pages-Workflow](.github/workflows/deploy.yml) soll bei Pushes auf main das gesamte Repository-Verzeichnis veröffentlichen. GitHub Actions muss als Pages-Quelle eingerichtet sein. Die statische Seite kann auch über Cloudflare Pages, Vercel oder Netlify bereitgestellt werden; eigene Domains erfordern eine separate Konfiguration.

### 🤖 Jährliche Aktualisierung der Jahreszahl

Der [jährliche Workflow](.github/workflows/auto-update-year.yml) sieht einen Cronjob am 1. Januar um 00:00 UTC (08:00 Uhr in China) und eine manuelle Auslösung vor. Er ermittelt das aktuelle Jahr, versucht, die Ziffern des Vorjahres in `index.html`, `README.md` und `README.en.md` zu ersetzen, und übernimmt Änderungen in einen Commit. Dieses deutsche README ist jahresunabhängig formuliert.

**Der Mechanismus ist konfiguriert, eine erfolgreiche jährliche Aktualisierung ist jedoch nicht nachgewiesen.**

- Die Jahreszahl ist statisch und ändert sich nicht anhand der lokalen Uhrzeit des Besuchers.
- `commit-message: write` steht nicht in der Liste der [unterstützten GitHub-Actions-Berechtigungen](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) und kann die Ausführung verhindern.
- Nach den [Auslöseregeln von GitHub](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow) löst ein Push mit dem standardmäßigen `GITHUB_TOKEN` normalerweise keinen weiteren Workflow aus. Auch ein erfolgreicher jährlicher Commit garantiert daher keine Pages-Bereitstellung.
- Die Actions-API lieferte bei der Prüfung keine früheren Läufe. Der nächste jährliche Updatevorgang ist getrennt im Workflow, im Quellcode auf main und auf der öffentlichen Seite zu prüfen. Kein Workflow wurde manuell ausgelöst.

## 📄 Lizenz

[MIT License](LICENSE)

## 🎉 Neujahrswunsch

Möge dein neues Jahr so strahlend sein wie ein Feuerwerk!
