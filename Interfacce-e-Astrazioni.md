<html>
<body>
<!--StartFragment--><h1>🔌 Interfacce e Astrazioni</h1>
<p>Il progetto usa interfacce e classi astratte per separare <strong>cosa</strong> fa una parte del gioco da <strong>come</strong><br>
lo fa, e per raccogliere in un solo punto il comportamento comune.</p>
<h2>Interfacce</h2>
<h3><code>RandomSource</code></h3>
<pre><code class="language-java">public interface RandomSource extends Serializable {
    int roll(int min, int max);
}
</code></pre>
<p>Rappresenta “qualcosa che sa tirare un numero casuale”. <code>Battle</code> riceve un <code>RandomSource</code> nel<br>
costruttore invece di usare direttamente <code>Math.random()</code>. L’implementazione usata è <code>DiceRoller</code>;<br>
un’implementazione diversa (per esempio con numeri fissi) permette combattimenti prevedibili, utili per i test.</p>
<h3><code>GameRepository</code></h3>
<pre><code class="language-java">public interface GameRepository {
    void save(Game game) throws IOException;
    Game load() throws IOException;
}
</code></pre>
<p>Descrive il salvataggio senza dire dove né in che formato. Implementazioni: <code>JsonGameRepository</code><br>
(usata dal gioco) e <code>FileGameRepository</code> (serializzazione Java). I controller conoscono solo l’interfaccia.</p>
<h3><code>TypeAdapterFactory</code> (della libreria Gson)</h3>
<p><code>ClassNameAdapterFactory</code> implementa questa interfaccia di Gson per salvare in JSON anche la classe<br>
reale degli oggetti. Vedi <a href="Persistenza-dei-Dati">Persistenza dei Dati</a>.</p>
<h2>Classi astratte</h2>

Classe astratta | Cosa raccoglie | Cosa lascia alle sottoclassi
-- | -- | --
Entity | vita, attacco, difesa, subire danni, curarsi | — (è la base comune di eroi e nemici)
Adventurer | livello, esperienza, inventario, equipaggiamento, fontane | canEquip(Weapon): quali armi può usare la classe
Enemy | esperienza data, danni extra sulla debolezza | getWeakness(), getEvasion() (ridefinibili)
Boss | seconda fase sotto metà vita | specialMove(Adventurer): la mossa speciale
Item | nome, livello (1–3) | equipOn(Adventurer), getBonusDescription()
EquippableItem | affinità | —
Weapon | bonus all’attacco | — (le sottoclassi Sword e Wand distinguono le classi di eroe)


<h2>Enum</h2>
<p><code>Affinity</code>, <code>AttackType</code>, <code>BattleAction</code>, <code>RoomType</code> e <code>Stat</code> rappresentano insiemi fissi di valori.<br>
Usare enum invece di numeri o stringhe evita valori non validi e rende il codice più leggibile<br>
(per esempio <code>switch (action) { case ATTACK -&gt; ... }</code>).</p>
<h2>Polimorfismo in pratica</h2>
<ul>
<li><code>Battle</code> combatte con un qualsiasi <code>Enemy</code>; se è un <code>Boss</code>, chiama la sua <code>specialMove</code>.</li>
<li>La schermata dell’inventario chiama <code>item.equipOn(hero)</code> senza sapere che tipo di oggetto sia:<br>
ogni oggetto sa come equipaggiarsi.</li>
<li><code>Enemy</code> ridefinisce <code>takeDamage</code> per applicare il bonus sulla debolezza; <code>Demon</code> lo ridefinisce<br>
ancora per la sua barriera.</li>
</ul>
<!-- notionvc: 62fd86c3-a7be-4033-b942-85b4ce7029df --><!--EndFragment-->
</body>
</html># 🔌 Interfacce e Astrazioni

Il progetto usa interfacce e classi astratte per separare **cosa** fa una parte del gioco da **come**
lo fa, e per raccogliere in un solo punto il comportamento comune.

## Interfacce

### `RandomSource`

```java
public interface RandomSource extends Serializable {
    int roll(int min, int max);
}
```

Rappresenta “qualcosa che sa tirare un numero casuale”. `Battle` riceve un `RandomSource` nel
costruttore invece di usare direttamente `Math.random()`. L’implementazione usata è `DiceRoller`;
un’implementazione diversa (per esempio con numeri fissi) permette combattimenti prevedibili, utili per i test.

### `GameRepository`

```java
public interface GameRepository {
    void save(Game game) throws IOException;
    Game load() throws IOException;
}
```

Descrive il salvataggio senza dire dove né in che formato. Implementazioni: `JsonGameRepository`
(usata dal gioco) e `FileGameRepository` (serializzazione Java). I controller conoscono solo l’interfaccia.

### `TypeAdapterFactory` (della libreria Gson)

`ClassNameAdapterFactory` implementa questa interfaccia di Gson per salvare in JSON anche la classe
reale degli oggetti. Vedi [Persistenza dei Dati](https://github.com/MicheleAntolini/RPG129230/wiki/Persistenza-dei-Dati).

## Classi astratte

| Classe astratta | Cosa raccoglie | Cosa lascia alle sottoclassi |
| --- | --- | --- |
| `Entity` | vita, attacco, difesa, subire danni, curarsi | — (è la base comune di eroi e nemici) |
| `Adventurer` | livello, esperienza, inventario, equipaggiamento, fontane | `canEquip(Weapon)`: quali armi può usare la classe |
| `Enemy` | esperienza data, danni extra sulla debolezza | `getWeakness()`, `getEvasion()` (ridefinibili) |
| `Boss` | seconda fase sotto metà vita | `specialMove(Adventurer)`: la mossa speciale |
| `Item` | nome, livello (1–3) | `equipOn(Adventurer)`, `getBonusDescription()` |
| `EquippableItem` | affinità | — |
| `Weapon` | bonus all’attacco | — (le sottoclassi `Sword` e `Wand` distinguono le classi di eroe) |

## Enum

`Affinity`, `AttackType`, `BattleAction`, `RoomType` e `Stat` rappresentano insiemi fissi di valori.
Usare enum invece di numeri o stringhe evita valori non validi e rende il codice più leggibile
(per esempio `switch (action) { case ATTACK -> ... }`).

## Polimorfismo in pratica

- `Battle` combatte con un qualsiasi `Enemy`; se è un `Boss`, chiama la sua `specialMove`.
- La schermata dell’inventario chiama `item.equipOn(hero)` senza sapere che tipo di oggetto sia:
ogni oggetto sa come equipaggiarsi.
- `Enemy` ridefinisce `takeDamage` per applicare il bonus sulla debolezza; `Demon` lo ridefinisce
ancora per la sua barriera.