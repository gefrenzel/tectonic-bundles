# tectonic-bundles

Spiegel eines TeX-Live-Bündels für [Tectonic](https://tectonic-typesetting.github.io) (ab Version 0.16, Format `.ttb`).
Gebraucht für die PDF-Erzeugung der Eisenbahnschule-Kurse, weil das Standardbündel von Tectonic auf TeX Live 2022 stehen geblieben ist.

## Inhalt

| Datei | Quelle | sha256 |
|---|---|---|
| `texlive2025-0308.ttb` | TeX Live 2025, gebaut von arthomnix, https://arthomnix.dev/tectonic/texlive2025-0308.ttb (Ankündigung: tectonic-typesetting/tectonic#1269) | `dbe629f5042ceb3afc914d302ccf48c5caa6cf0d2458855e54c1b0ead92c4848` |

Die Datei liegt als Release-Asset vor, nicht im Repository.
TeX Live besteht aus freier Software, ein Spiegel ist erlaubt. Lizenzen der einzelnen Pakete stehen im Bündel selbst.

## Nutzung

    tectonic --bundle https://github.com/gefrenzel/tectonic-bundles/releases/download/texlive2025-0308/texlive2025-0308.ttb datei.tex
