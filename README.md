<div align="center">

<img src="docs/assets/banner.svg" alt="PANTERAS Scouting" width="100%">

### App web de scouting de partidos FRC para el equipo Panteras 2283

![Estado](https://img.shields.io/badge/estado-publicado_mar_2026-2ea44f?style=for-the-badge)
![React](https://img.shields.io/badge/React_+_Vite-build-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Pages](https://img.shields.io/badge/GitHub_Pages-gh--pages-222?style=for-the-badge&logo=github)
![Licencia](https://img.shields.io/badge/licencia-Apache_2.0-blue?style=for-the-badge)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Dónde está el código](#-dónde-está-el-código)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
**PANTERAS Scouting** es una app web para registrar el desempeño de robots por partido (temporada FRC 2026): número de partido, alianza, FUEL anotado en autónomo y teleop, climb, defensa, fallas, calificación del human player y notas. Muestra historial, promedios y ranking en vivo, exporta a CSV y sincroniza con la nube (Google Apps Script).

```mermaid
flowchart LR
  S[Scouter en la tribuna] --> A[PANTERAS Scouting<br/>web en el celular]
  A -- COPY / DOWNLOAD CSV --> C[CSV]
  A -- Cloud Sync --> G[Google Apps Script<br/>hoja del equipo]
  A --> I[Historial · Insights · Ranking]
```

Publicada en **https://happenedspice17.github.io/Panteras-scouter/** (rama `gh-pages`).

## 📦 Dónde está el código
| Rama | Qué tiene |
|---|---|
| `main` | `LICENSE`, este README y archivos del repo |
| `gh-pages` | solo el **build compilado** (`index.html` + `assets/`) que sirve GitHub Pages; último deploy 27 mar 2026 |

> El código fuente (React + Vite) **no está en el repo**. Para editar la app hay que subirlo a `main`; el build de `gh-pages` no se edita a mano.

## 🗂️ Estructura
```
LICENSE         Apache 2.0
docs/assets/    banner del README
tools/mapa.py   mapa del repo para Claude (MAPA.md)
```

## 🤖 Para Claude y otras IAs
Lee [`MAPA.md`](MAPA.md) y [`CLAUDE.md`](CLAUDE.md). No edites `gh-pages` a mano.

## 📄 Licencia
[Apache 2.0](LICENSE) · © Happenedspice17 · Panteras 2283.
