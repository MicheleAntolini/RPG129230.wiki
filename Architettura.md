<html>
<body>
<!--StartFragment--><h1>🏗️ Architettura</h1>
<h2>Separazione tra modello e interfaccia grafica</h2>
<p>Il progetto segue l’idea del pattern <strong>MVC (Model – View – Controller)</strong>:</p>
<ul>
<li><strong>Model:</strong> tutte le regole del gioco (eroi, nemici, oggetti, combattimento, dungeon, partita).<br>
Le classi del model <strong>non importano mai JavaFX</strong>: non sanno come verranno mostrate.</li>
<li><strong>View:</strong> le schermate, descritte nei file FXML (creati con SceneBuilder) e nel foglio di stile<br>
<code>style.css</code>.</li>
<li><strong>Controller:</strong> le classi del package <code>view</code> che collegano i bottoni delle schermate ai metodi<br>
del model e aggiornano le scritte.</li>
</ul>
<p>Grazie a questa separazione, la stessa logica di gioco potrebbe essere usata da un’interfaccia<br>
diversa (web, mobile, console) riscrivendo solo la parte grafica. Vedi la pagina<br>
<a href="Estendibilit%C3%A0">Estendibilità</a>.</p>
<pre><code>             ┌──────────────────────────┐
  FXML + CSS │  view (controller JavaFX)│  ← unica parte che conosce JavaFX
             └────────────┬─────────────┘
                          │ usa
             ┌────────────▼─────────────┐
             │   Game (la partita)      │
             └────────────┬─────────────┘
          ┌───────────────┼──────────────────┐
     ┌────▼────┐    ┌─────▼─────┐      ┌─────▼──────┐
     │ dungeon │    │  entità   │      │   item     │
     │ (Battle,│    │ (eroi,    │      │ (oggetti,  │
     │ Level..)│    │ nemici,   │      │ inventario)│
     └─────────┘    │ boss)     │      └────────────┘
                    └───────────┘
             ┌──────────────────────────┐
             │ saves (salvataggio)      │  ← usata dai controller tramite interfaccia
             └──────────────────────────┘
</code></pre>
<h2>Organizzazione in package</h2>

Package | Responsabilità
-- | --
rpg129230 (radice) | Avvio dell’applicazione (Main), la partita (Game), la base comune delle entità (Entity) e la casualità (Dice, RandomSource, DiceRoller)
goodentity | L’eroe e le sue classi giocabili
badentity | I nemici comuni
bossentity | I boss e le loro mosse speciali
item | Gli oggetti e l’inventario
dungeon | La struttura del dungeon (livelli, porte), il combattimento e gli scrigni
enums | I valori fissi del gioco (affinità, tipi di attacco, azioni, tipi di stanza, statistiche)
saves | Il salvataggio e il caricamento della partita
view | L’applicazione JavaFX e i controller delle schermate


<h2>Flusso di una partita</h2>
<pre><code>MainMenu ──(nome + classe)──► Doors ──(porta)──┬──► Battle ──(fine)──► Doors / MainMenu
   ▲                            │              ├──► Fountain ────────► Doors
   │                            │              └──► scrigno (avviso) ─► Doors
   └──(Load game)               ├──► Inventory ──────────────────────► Doors
                                └──► boss ──► Battle ──► MainMenu (vittoria o sconfitta)
</code></pre>
<p>La classe <code>RpgApp</code> gestisce il passaggio tra le schermate e tiene la partita in corso (<code>Game</code>),<br>
così ogni controller può recuperarla.</p>
<!-- notionvc: 36fe1d2a-732f-4c70-949f-1decababe384 --><!--EndFragment-->
</body>
</html># 🏗️ Architettura

## Separazione tra modello e interfaccia grafica

Il progetto segue l’idea del pattern **MVC (Model – View – Controller)**:

- **Model:** tutte le regole del gioco (eroi, nemici, oggetti, combattimento, dungeon, partita).
Le classi del model **non importano mai JavaFX**: non sanno come verranno mostrate.
- **View:** le schermate, descritte nei file FXML (creati con SceneBuilder) e nel foglio di stile
`style.css`.
- **Controller:** le classi del package `view` che collegano i bottoni delle schermate ai metodi
del model e aggiornano le scritte.

Grazie a questa separazione, la stessa logica di gioco potrebbe essere usata da un’interfaccia
diversa (web, mobile, console) riscrivendo solo la parte grafica. Vedi la pagina
[Estendibilità](https://github.com/MicheleAntolini/RPG129230/wiki/Estendibilit%C3%A0).

```
             ┌──────────────────────────┐
  FXML + CSS │  view (controller JavaFX)│  ← unica parte che conosce JavaFX
             └────────────┬─────────────┘
                          │ usa
             ┌────────────▼─────────────┐
             │   Game (la partita)      │
             └────────────┬─────────────┘
          ┌───────────────┼──────────────────┐
     ┌────▼────┐    ┌─────▼─────┐      ┌─────▼──────┐
     │ dungeon │    │  entità   │      │   item     │
     │ (Battle,│    │ (eroi,    │      │ (oggetti,  │
     │ Level..)│    │ nemici,   │      │ inventario)│
     └─────────┘    │ boss)     │      └────────────┘
                    └───────────┘
             ┌──────────────────────────┐
             │ saves (salvataggio)      │  ← usata dai controller tramite interfaccia
             └──────────────────────────┘
```

## Organizzazione in package

| Package | Responsabilità |
| --- | --- |
| `rpg129230` (radice) | Avvio dell’applicazione (`Main`), la partita (`Game`), la base comune delle entità (`Entity`) e la casualità (`Dice`, `RandomSource`, `DiceRoller`) |
| `goodentity` | L’eroe e le sue classi giocabili |
| `badentity` | I nemici comuni |
| `bossentity` | I boss e le loro mosse speciali |
| `item` | Gli oggetti e l’inventario |
| `dungeon` | La struttura del dungeon (livelli, porte), il combattimento e gli scrigni |
| `enums` | I valori fissi del gioco (affinità, tipi di attacco, azioni, tipi di stanza, statistiche) |
| `saves` | Il salvataggio e il caricamento della partita |
| `view` | L’applicazione JavaFX e i controller delle schermate |

## Flusso di una partita

```
MainMenu ──(nome + classe)──► Doors ──(porta)──┬──► Battle ──(fine)──► Doors / MainMenu
   ▲                            │              ├──► Fountain ────────► Doors
   │                            │              └──► scrigno (avviso) ─► Doors
   └──(Load game)               ├──► Inventory ──────────────────────► Doors
                                └──► boss ──► Battle ──► MainMenu (vittoria o sconfitta)
```

La classe `RpgApp` gestisce il passaggio tra le schermate e tiene la partita in corso (`Game`),
così ogni controller può recuperarla.