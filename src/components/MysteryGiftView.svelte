<script lang="ts">
  import { mysteryGiftGames, mysteryGiftDns, mysteryGiftSources } from '../lib/data';
  import { version } from '../lib/stores';

  let gameId = 'hgss';
  $: game = mysteryGiftGames.find((g) => g.id === gameId) ?? mysteryGiftGames[0];
</script>

<h2>Regalo misterioso</h2>

<p class="muted">
  Los servidores oficiales ya no existen, pero un DNS de la comunidad permite seguir recibiendo
  eventos en los juegos de DS. El servidor entrega los regalos al azar: no se puede elegir cuál
  llega y puede repetirse.
</p>

<div class="row games">
  {#each mysteryGiftGames as g (g.id)}
    <button class="pill-btn" class:active={gameId === g.id} on:click={() => (gameId = g.id)}>
      {g.label}
    </button>
  {/each}
</div>

<details class="card">
  <summary><strong>Cómo conectarse</strong></summary>
  <p>
    DNS primario: <code>{mysteryGiftDns.primary}</code><br />
    <span class="muted">Si no funciona, probá: {mysteryGiftDns.alternatives.join(' o ')}.</span>
  </p>
  <ol>
    {#if game.gen === 4}
      <li>En el menú inicial del juego, entrá a la configuración de Nintendo WFC.</li>
      <li>Creá una conexión y poné el DNS a mano.</li>
      <li>
        Necesitás una red abierta o WEP (algunos hotspots de celular sirven). Son redes inseguras:
        activala solo mientras descargás el regalo.
      </li>
      <li>Descargá desde «Regalo misterioso» y retiralo con el repartidor del Poké Mart.</li>
      <li>Solo entran 3 Wonder Cards: retirá el regalo antes de borrar una.</li>
    {:else}
      <li>En los ajustes de internet de la consola, desactivá el DNS automático y poné el DNS a mano.</li>
      <li>Descargá desde «Regalo misterioso» y retiralo con el repartidor del Centro Pokémon.</li>
      <li>Entran 12 Wonder Cards: retirá el regalo antes de borrar una.</li>
    {/if}
  </ol>
</details>

{#each game.sections as s (game.id + s.id)}
  <h3 class="sec">{s.title} ({s.gifts.length})</h3>
  {#if s.note}<p class="muted">{s.note}</p>{/if}
  <ul class="gifts">
    {#each s.gifts as gift (gift.id)}
      <li class="card">
        <strong>{gift.name}</strong>
        {#if gift.count}<span class="badge">×{gift.count}</span>{/if}
        {#if gift.level !== null}<span class="muted">Nv. {gift.level}</span>{/if}
        {#if gift.detail}<div class="muted">{gift.detail}</div>{/if}
        {#if gift.versionNotes?.[$version]}<div>{gift.versionNotes[$version]}</div>{/if}
      </li>
    {/each}
  </ul>
{/each}

<p class="muted attr">
  Lista según el post de r/wiimmfi; niveles, eventos y DNS según las otras fuentes:
  {#each mysteryGiftSources as src, i}
    {i > 0 ? ' · ' : ''}<a href={src.url} target="_blank" rel="noopener noreferrer">{src.label}</a>
  {/each}
</p>

<style>
  .games {
    margin-bottom: 0.8rem;
  }
  summary {
    cursor: pointer;
  }
  .sec {
    margin-top: 1rem;
  }
  .gifts {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 0.5rem;
  }
  .gifts li {
    margin: 0;
  }
</style>
