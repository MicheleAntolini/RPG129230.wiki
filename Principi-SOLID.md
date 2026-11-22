# 🧩 Principi SOLID

- **Single Responsibility:** ogni classe ha un compito preciso (per esempio `Inventory` gestisce solo
gli oggetti, `Battle` solo il combattimento, i controller solo la loro schermata).
- **Open/Closed:** nuovi nemici, boss e oggetti si aggiungono creando nuove sottoclassi, senza
modificare `Battle`, `Inventory` o i controller. Allo stesso modo, un nuovo tipo di salvataggio
si aggiunge implementando `GameRepository`.
- **Liskov Substitution:** ogni sottoclasse può essere usata al posto della superclasse
(un `Boss` è un `Enemy` e combatte con le stesse regole, un `Knight` è un `Adventurer`).
- **Interface Segregation:** le capacità particolari stanno solo dove servono: la mossa speciale
solo nei `Boss`, l’affinità solo negli oggetti equipaggiabili (`EquippableItem`).
- **Dependency Inversion:** `Battle` dipende dall’interfaccia `RandomSource` e non da una classe
concreta per i numeri casuali; i controller dipendono dall’interfaccia `GameRepository` e non
dal salvataggio su file.

## Esempi di miglioramenti fatti durante lo sviluppo

- **Oggetti che si equipaggiano da soli:** inizialmente la schermata dell’inventario controllava il tipo
di ogni oggetto con una catena di `instanceof`. Ora ogni `Item` implementa `equipOn` e
`getBonusDescription`, e un nuovo oggetto non richiede di modificare l’inventario (Open/Closed).
- **Casualità tramite interfaccia:** `Battle` dipendeva direttamente da `Dice`; ora dipende da
`RandomSource` (Dependency Inversion).
- **Salvataggio tramite interfaccia:** il salvataggio era una classe statica usata direttamente dai
controller; ora c’è `GameRepository` con due implementazioni (Dependency Inversion, Open/Closed).

## Limiti consapevoli

- `Battle` è la classe più grande, perché gestisce tutte le regole del turno (attacchi speciali,
ricariche, stordimento, effetti delle collane, mosse dei boss). Una possibile evoluzione è spostare
gli effetti delle collane e gli attacchi speciali in classi dedicate.
- La creazione dei nemici per livello (`Level`), dei boss (`Dungeon`) e degli oggetti negli scrigni
(`Chest`) usa uno `switch`: aggiungere un nuovo tipo richiede di modificare quel punto.