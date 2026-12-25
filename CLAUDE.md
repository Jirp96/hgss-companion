# HGSS Companion

App web estática de apoyo para Pokémon HeartGold / SoulSilver: eventos diarios/semanales,
revanchas, ruta diaria, guía de progresión y regalos misteriosos. Svelte 4 + TypeScript +
Vite 4, publicada en GitHub Pages. Sin backend: el estado del usuario vive en `localStorage`.

## Comandos

```bash
npm install
npm run dev               # servidor en :5173
npm run build             # build a dist/
npm run check             # svelte-check
npm test                  # Vitest (pathfinding de la ruta)
npm run scrape            # regenera trainer-rematches.json desde Serebii
npm run docs:progresion   # regenera PROGRESION.md
```

Los scripts de npm cargan `scripts/crypto-polyfill.cjs` para Node < 16.17. CI usa Node 20.

## Estructura

- `src/App.svelte`: pestañas (sin router); cada pestaña es un componente en `src/components/`.
- `src/lib/data.ts`: único punto de importación de los JSON, les aplica los tipos.
- `src/lib/types.ts`: tipos del dominio.
- `src/lib/stores.ts`: stores persistidos (prefijo `hgss:`).
- `src/lib/route.ts`: orden de eventos minimizando cruces Johto/Kanto (con tests).
- `src/app.css`: tema y clases compartidas (`card`, `pill-btn`, `badge`, `muted`, `table.stack`).

## Datos (`src/lib/data/`)

| Archivo | Origen |
|---|---|
| `trainer-rematches.json` | Generado por `npm run scrape`; no editar a mano |
| `events.json`, `gym-rematches.json` | Curado a mano desde Serebii |
| `map.json` | Curado a mano |
| `progression.json` | Curado a mano; `PROGRESION.md` se genera desde acá, no editarlo |
| `mystery-gifts.json` | Curado a mano (ver abajo) |

En `mystery-gifts.json`, qué regalos hay en cada juego sale del post de r/wiimmfi
(`reddit.com/r/wiimmfi/comments/fugd8l/`). Reddit bloquea la lectura automática: para
actualizarlo hay que pegar el texto a mano. Niveles, nombres de evento y DNS vienen de
Shacknews y PokéBase. La dirección DNS puede cambiar con el tiempo.

## Convenciones

- Textos de la UI en español (rioplatense, con voseo); identificadores y comentarios en inglés.
- Cada dato mostrado en la UI cita su fuente.
- Las vistas deben funcionar en móvil (ver `table.stack` para tablas) y en tema claro/oscuro.
- El selector HG/SS (`version`) cambia notas (`versionNotes`) y el color de acento.
- `base` de Vite es `/hgss-companion/` salvo que se defina `BASE_PATH`.
- Cada push a `main` publica el sitio (`.github/workflows/deploy.yml`).
