<html>
<body>
<!--StartFragment--><h1>🎮 Funzionalità</h1>
<h2>Menu principale</h2>
<ul>
<li>Scelta del <strong>nome</strong> dell’eroe (obbligatorio: se il campo è vuoto compare un avviso).</li>
<li>Scelta della <strong>classe</strong>: Cavaliere (<em>Knight</em>) o Mago (<em>Mage</em>).</li>
<li><strong>Caricamento</strong> di una partita salvata.</li>
<li>Schermata <strong>How to play</strong> con le regole del gioco.</li>
</ul>
<h2>Le classi dell’eroe</h2>

Classe | Vita | Attacco | Difesa | Arma
-- | -- | -- | -- | --
Knight | 110–160 | 8–13 | 20–28 | spade
Mage | 70–100 | 25–32 | 10–15 | bacchette


<p>Le statistiche iniziali sono casuali entro questi intervalli. Ogni eroe parte con un’arma di livello 1<br>
della propria classe.</p>
<h2>Il dungeon</h2>
<ul>
<li>Il dungeon ha <strong>3 livelli</strong>, ognuno di <strong>4 stanze</strong>.</li>
<li>In ogni stanza il giocatore sceglie tra <strong>3 porte</strong>; su ogni porta sono indicate le probabilità<br>
di trovare un nemico, uno scrigno o una fontana.</li>
<li>Alla fine del terzo livello c’è la battaglia con il <strong>boss</strong>, scelto a caso all’inizio della partita.</li>
</ul>
<h3>Le stanze</h3>
<ul>
<li><strong>Nemico:</strong> parte una battaglia. I nemici dipendono dal livello:<br>
livello 1 Zombie e Scheletro, livello 2 Lupo e Fantasma, livello 3 Vampiro e Lupo mannaro.</li>
<li><strong>Scrigno:</strong> contiene un oggetto casuale di livello 1–3 (arma adatta alla classe dell’eroe,<br>
anello, collana o pozione), che finisce nello zaino.</li>
<li><strong>Fontana:</strong> il giocatore sceglie una statistica (vita, attacco o difesa) da aumentare del 10%.</li>
</ul>
<h2>Il combattimento</h2>
<p>Il combattimento è a turni, contro un nemico alla volta. All’inizio un tiro di dado (1–10, ripetuto in<br>
caso di pareggio) decide chi agisce per primo.</p>
<p>Azioni dell’eroe:</p>
<ul>
<li><strong>Attack</strong>, con tre tipi di attacco:
<ul>
<li><em>Basic attack</em>: colpisce sempre (tranne il Fantasma, che a volte schiva);</li>
<li><em>Power attack</em>: 180% dei danni, 70% di probabilità di colpire, si ricarica in 3 turni;</li>
<li><em>Stun attack</em>: 50% dei danni, 60% di probabilità di colpire, il nemico salta 2 turni,<br>
si ricarica in 4 turni.</li>
</ul>
</li>
<li><strong>Defend:</strong> riduce i danni del prossimo colpo nemico.</li>
<li><strong>Dodge:</strong> 30% di probabilità di schivare il prossimo colpo.</li>
<li><strong>Potion:</strong> beve una pozione tra quelle preparate nello slot (massimo 2) e recupera vita.</li>
</ul>
<p>Durante la battaglia lo schermo mostra la vita di eroe e nemico (con barre), gli effetti attivi<br>
(scudo, bonus, stordimento) e il racconto di ogni turno.</p>
<h3>Affinità e debolezze</h3>
<p>Armi, anelli e collane possono avere un’<strong>affinità</strong>: <em>Vital</em>, <em>Blessed</em> o <em>Protection</em>.</p>
<ul>
<li>Se l’arma ha l’affinità che corrisponde alla debolezza del nemico, i danni aumentano del 30%.</li>
<li>Se l’anello ha l’affinità della debolezza del boss, i danni ricevuti dal boss diminuiscono.</li>
<li>La collana, a ogni attacco base, ha il 50% di probabilità di attivare il suo effetto:<br>
<em>Blessed</em> +20% danni al prossimo attacco, <em>Vital</em> cura del 5% della vita massima,<br>
<em>Protection</em> scudo che annulla il prossimo colpo.</li>
</ul>
<h3>I boss</h3>
<p>Ogni boss ha una mossa speciale che si attiva quando scende sotto metà vita:</p>
<ul>
<li><strong>Lich:</strong> ogni due turni toglie all’eroe il 10% della sua vita massima.</li>
<li><strong>Demon:</strong> attiva una volta sola una barriera che dimezza i danni (tranne quelli della sua debolezza).</li>
<li><strong>Fallen Angel:</strong> ogni tanto lancia un attacco speciale molto potente (30% della vita massima dell’eroe).</li>
</ul>
<h2>Crescita dell’eroe</h2>
<ul>
<li>Ogni nemico sconfitto dà <strong>esperienza</strong>. L’esperienza necessaria per salire di livello aumenta<br>
a ogni livello (100 + 25 × (livello − 1)).</li>
<li>Al <strong>level up</strong> aumentano vita massima, attacco e difesa, e la vita torna piena.</li>
</ul>
<h2>Inventario</h2>
<ul>
<li>Slot per <strong>arma</strong>, <strong>anello</strong>, <strong>collana</strong> e fino a <strong>2 pozioni</strong>.</li>
<li>Lo <strong>zaino</strong> contiene gli oggetti trovati; da qui il giocatore sceglie cosa equipaggiare.<br>
L’oggetto tolto torna nello zaino.</li>
<li>Il Cavaliere può usare solo spade, il Mago solo bacchette.</li>
</ul>
<h2>Salvataggio</h2>
<ul>
<li>Dalla schermata delle porte si può <strong>salvare</strong> la partita in qualsiasi momento.</li>
<li>Dal menu principale si può <strong>caricarla</strong> e riprendere da dove si era rimasti.</li>
</ul>
<h2>Fine della partita</h2>
<ul>
<li><strong>Sconfitta:</strong> se la vita dell’eroe arriva a 0, si torna al menu principale.</li>
<li><strong>Vittoria:</strong> sconfiggendo il boss il dungeon è completato.</li>
</ul>
<!-- notionvc: 87fd5a63-3a1d-4034-abff-59a9b177417a --><!--EndFragment-->
</body>
</html>