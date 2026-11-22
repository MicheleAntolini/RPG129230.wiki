# 🔄 Estendibilità

Il progetto è pensato perché si possano aggiungere nuove funzionalità **aggiungendo classi**
invece di modificare quelle esistenti. Questa pagina spiega i meccanismi principali, con esempi
concreti.

## 1. Usare il gioco su altri dispositivi (web, mobile, …)

Le regole del gioco stanno tutte nel model, che **non dipende da JavaFX**. La parte grafica è
confinata nel package `view`.

Per una nuova interfaccia (per esempio una versione web) basta scrivere un nuovo strato di
presentazione che usi gli stessi metodi di `Game`:

- `new Game(hero)` per iniziare;
- `enterRoom(i)`, `useFountain(stat)`, `startBossBattle()` per muoversi nel dungeon;
- `getCurrentBattle().playerTurn(...)` ed `enemyTurn()` per combattere;
- `isGameOver()`, `isVictory()` per sapere com’è finita.

Il model resta identico.

## 2. Nuovo modo di salvare

Il gioco ha già due modi di salvare, entrambi implementazioni dell’interfaccia `GameRepository`:
`JsonGameRepository` (JSON, quello usato) e `FileGameRepository` (serializzazione di Java).
Si sceglie quale usare cambiando una riga in `RpgApp`.

Per aggiungerne un altro basta scrivere una nuova classe che implementa `GameRepository`, per esempio:

```java
public class ServerGameRepository implements GameRepository {
    @Override
    public void save(Game game) throws IOException { /* invia la partita a un server */ }

    @Override
    public Game load() throws IOException { /* scarica la partita dal server */ }
}
```

e usarla in `RpgApp`. I controller e il model non vanno toccati. Il formato JSON, essendo testo,
potrebbe essere letto anche da una versione del gioco non scritta in Java.

## 3. Nuovo nemico

1. Creare una sottoclasse di `Enemy` con le sue statistiche.
2. Se serve, ridefinire `getWeakness()` (debolezza) e `getEvasion()` (schivata).
3. Aggiungerlo tra i nemici del livello in `Level.createEnemy()`.

`Battle` non cambia: combatte con qualsiasi `Enemy`.

## 4. Nuovo boss

1. Creare una sottoclasse di `Boss`.
2. Implementare `specialMove(Adventurer target)` con la sua mossa speciale. Il metodo restituisce
`true` se la mossa sostituisce l’attacco normale di quel turno.
3. Aggiungerlo all’elenco dei boss possibili in `Dungeon`.

`Battle` chiama già `specialMove` per qualsiasi boss.

## 5. Nuovo oggetto

1. Creare una sottoclasse di `Item` (o di `EquippableItem` / `Weapon` se ha un’affinità o è un’arma).
2. Implementare `equipOn(Adventurer hero)`, cioè cosa succede quando lo si equipaggia, e
`getBonusDescription()`, cioè come descrivere il bonus.
3. Aggiungerlo agli oggetti possibili in `Chest`.

La schermata dell’inventario funziona già con il nuovo oggetto: chiede all’oggetto stesso di
equipaggiarsi e di descriversi, senza controllare di che tipo sia.

## 6. Nuova classe di eroe

1. Creare una sottoclasse di `Adventurer` con le statistiche iniziali e l’arma di partenza.
2. Implementare `canEquip(Weapon weapon)` per dire quali armi può usare.
3. Aggiungere un bottone nel menu principale.

## 7. Casualità controllabile

`Battle` riceve i numeri casuali da un `RandomSource`. Passando un’implementazione diversa
(per esempio una che restituisce sempre gli stessi numeri) si possono ottenere combattimenti
prevedibili, utili per i test automatici o per una futura modalità “replay”.

## 8. Bilanciamento

I valori principali (ricariche degli attacchi, turni di stordimento, numero di stanze e porte,
slot delle pozioni) sono costanti con un nome all’inizio delle classi, quindi si possono
modificare in un solo punto.