# HGSS Companion

Companion web para **Pokémon HeartGold / SoulSilver**: eventos diarios y semanales,
revanchas (rematches) de líderes y entrenadores, y una ruta diaria que minimiza los
cruces entre Johto y Kanto. App estática, pensada para **GitHub Pages**.

> Los datos provienen de **[Serebii.net](https://www.serebii.net/heartgoldsoulsilver)**, salvo los de
> Regalo misterioso (ver [Datos](#datos-srclibdata)).
> Proyecto de fans, sin afiliación con Nintendo / Game Freak.

## Funcionalidades

- **Versión** HeartGold / SoulSilver (cambia notas específicas y el acento visual).
- **Hoy / Semana / Día**: eventos filtrados por día y versión.
- **Marcar como hecho** (checklist con reset diario) — `localStorage`.
- **Recordatorios** con notificaciones del navegador (solo con la pestaña abierta).
- **Rematches**: 16 líderes + 43 entrenadores, con filtros por región y día de llamada, y equipos.
- **Ruta**: ordena los eventos del día minimizando cruces de región (grafo + TSP).
- **Progresión**: guía completa de la historia (72 pasos) — gimnasios de Johto, Liga, viaje a Kanto,
  gimnasios de Kanto, Liga x2, Red y los legendarios/regalos del post-juego — con línea de tiempo,
  tablero de las 16 medallas, links a Serebii y checklist permanente. La misma guía en texto está
  en [`PROGRESION.md`](PROGRESION.md).

- **Regalos**: eventos de Regalo misterioso separados por juego (HGSS, DP, Platinum, Gen V), con los pasos
  para conectarse por DNS.

## Arquitectura

GitHub Pages es estático y Serebii no tiene API (y CORS bloquea el `fetch` en runtime),
así que los datos se **scrapean una vez en build-time a JSON** commiteado. Como HGSS es
un juego congelado, esos JSON son prácticamente permanentes.

```
serebii  ──(npm run scrape)──▶  src/lib/data/*.json  ──▶  app Svelte  ──▶  GitHub Pages
```

### Datos (`src/lib/data/`)

| Archivo | Origen | Cómo se genera |
|---|---|---|
| `trainer-rematches.json` | `rematch-<día>.shtml` (×7) | **Scrapeado** por `scripts/scrape.mjs` |
| `events.json` | `dailyevent.shtml` | Curado a mano (set fijo y chico) |
| `gym-rematches.json` | `gym-rematch.shtml` | Curado a mano |
| `map.json` | — | Curado a mano (la topología no está tabulada en Serebii) |
| `progression.json` | Bulbapedia / Serebii | Curado a mano; `PROGRESION.md` se genera desde acá |

| `mystery-gifts.json` | r/wiimmfi; detalles de Shacknews / PokéBase | Curado a mano (cita sus fuentes en `sources`) |

Cada JSON incluye `sourceUrl` para la atribución en la UI.

## Desarrollo

```bash
npm install
npm run dev       # servidor de desarrollo
npm run build     # build de producción a dist/
npm test          # tests del pathfinding (Vitest)
npm run scrape    # regenera trainer-rematches.json desde Serebii
npm run docs:progresion   # regenera PROGRESION.md desde progression.json
```

> **Node 16**: el proyecto usa Vite 4 / Svelte 4 y un pequeño polyfill
> (`scripts/crypto-polyfill.cjs`) porque Node < 16.17 no expone `crypto.getRandomValues`
> en el módulo `node:crypto`. En Node 18+ el polyfill es inofensivo.

## Deploy (GitHub Pages)

`.github/workflows/deploy.yml` compila y publica `dist/` en cada push a `main`.
El `base` de Vite se deriva del nombre del repo (`BASE_PATH`). En **Settings → Pages**
elegí **GitHub Actions** como source.

## Notas / pendientes

- `trade.shtml` (in-game trades) no está incluido aún; se puede agregar como sección extra.
- Los números de Pokégear de los entrenadores se obtienen registrándolos en el juego;
  la app indica el día/horario de llamada (ver Serebii para cómo conseguir cada número).
