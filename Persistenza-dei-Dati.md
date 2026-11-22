# 💾 Persistenza dei Dati

## Come sono organizzati i dati

Tutto lo stato di una partita parte da un unico oggetto, `Game`. Da lì si raggiunge tutto il resto:

```
Game
 ├── Adventurer (l'eroe: statistiche, livello, esperienza)
 │     └── Inventory
 │           ├── arma, anello, collana equipaggiati
 │           ├── slot delle pozioni (max 2)
 │           └── zaino (List<Item>)
 ├── Dungeon
 │     ├── 3 Level
 │     │     └── 3 Door della stanza corrente
 │     └── Boss finale
 ├── Battle in corso (se c'è)
 │     ├── l'eroe e il nemico
 │     ├── effetti attivi (difesa, schivata, scudo, bonus, stordimento)
 │     ├── ricariche degli attacchi speciali
 │     └── RandomSource
 ├── fontana disponibile (sì/no)
 └── ultimo oggetto trovato
```

Alcune scelte sui dati:

- i campi sono **privati** (o protetti nelle superclassi) e si leggono tramite getter;
- le liste dell’inventario sono restituite come **copie in sola lettura** (`List.copyOf`), così
possono essere modificate solo dai metodi di `Inventory`;
- i valori fissi (affinità, tipi di attacco, azioni, stanze, statistiche) sono **enum**, così non si
possono usare valori sbagliati;
- i valori di bilanciamento (ricariche, turni di stordimento, numero di stanze e porte, slot delle
pozioni) sono **costanti** (`static final`) con un nome, invece di numeri sparsi nel codice.

## Persistenza

La partita viene salvata **tutta intera** in un file di testo in formato **JSON**, usando la libreria
**Gson** di Google (scaricata automaticamente da Gradle).

- per salvare, l’oggetto `Game` viene trasformato in JSON: Gson segue da solo tutti i riferimenti
e salva anche l’eroe, l’inventario, il dungeon, eccetera;
- per caricare, il file viene letto e trasformato di nuovo in un oggetto `Game`;
- il file si chiama `savegame.json` e si trova nella cartella da cui viene avviato il gioco.
Si può aprire con un qualsiasi editor di testo. È escluso dal repository tramite `.gitignore`;
- la partita si salva dalla schermata delle porte, cioè quando non c’è una battaglia in corso.

Esempio di una parte del file:

```json
{
  "hero": {
    "class": "it.unicam.cs.mpgc.rpg129230.goodentity.Mage",
    "data": {
      "level": 4,
      "experience": 41,
      "inventory": {
        "weapon": {
          "class": "it.unicam.cs.mpgc.rpg129230.item.Wand",
          "data": { "name": "Wand", "level": 1 }
        },
        ...
```

### Salvare oggetti di cui si conosce solo la superclasse

Il gioco usa molto l’ereditarietà: nello zaino ci sono degli `Item` che in realtà sono `Sword`,
`Ring` o `Potion`, il boss è un `Boss` che in realtà è un `Lich` o un `Demon`, e così via.
Il JSON di per sé salva solo i valori, non la classe di un oggetto.

Per risolvere questo problema c’è la classe `ClassNameAdapterFactory`: per ogni campo che ha come tipo
una classe astratta o un’interfaccia del gioco, salva anche il nome della classe vera
(`"class": ...`) e i suoi dati (`"data": ...`). Al caricamento usa quel nome per ricreare
l’oggetto della classe giusta, accettando per sicurezza solo classi del gioco compatibili con il campo.

### Separazione tra “cosa” e “come”

Il salvataggio è diviso in due parti:

```java
public interface GameRepository {
    void save(Game game) throws IOException;
    Game load() throws IOException;
}
```

- `GameRepository` è un’**interfaccia**: descrive cosa si può fare (salvare e caricare) ma non dove
né in che formato.
- Ci sono **due implementazioni**:
    - `JsonGameRepository`: salva in formato JSON con Gson (**quella usata dal gioco**);
    - `FileGameRepository`: salva con la serializzazione di Java (le classi della partita implementano
    `Serializable`).
- Gli errori specifici di ciascun formato vengono trasformati in `IOException`, così l’interfaccia
non dipende dal modo in cui si salva.
- I controller usano solo l’interfaccia, tramite `RpgApp.getRepository()`. L’unico punto in cui si
sceglie il formato è la creazione del repository in `RpgApp`: passare da JSON a serializzazione
(o a un nuovo formato) richiede di cambiare **una sola riga**.

Vedi anche [Estendibilità](https://github.com/MicheleAntolini/RPG129230/wiki/Estendibilit%C3%A0).

### Gestione degli errori

- Se il salvataggio non riesce, compare una finestrella con il motivo.
- Se si prova a caricare quando non esiste un salvataggio (o il file non è valido), compare il
messaggio “No saved game found.” e si resta nel menu.