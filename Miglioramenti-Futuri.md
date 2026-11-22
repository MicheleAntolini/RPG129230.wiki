# 📈 Miglioramenti Futuri

- **Test automatici con JUnit:** grazie a `RandomSource` si possono creare combattimenti con numeri
prevedibili e verificare le regole del gioco.
- **Alleggerire `Battle`:** spostare gli effetti delle collane e gli attacchi speciali in classi dedicate.
- **Creazione di nemici, boss e oggetti senza `switch`:** per esempio con un registro di “fabbriche”,
così un nuovo tipo si aggiunge senza modificare `Level`, `Dungeon` o `Chest`.
- **Più slot di salvataggio:** un `GameRepository` che riceve il nome dello slot.
- **Nuove stanze**, per esempio un negozio: un nuovo valore di `RoomType` e la sua gestione in `Game`.
- **Più livelli o dungeon generati in modo diverso.**
- **Nuove classi di eroe** con armi e abilità proprie.
- **Versione web o mobile:** una nuova interfaccia che usa lo stesso model; il salvataggio JSON può
essere letto anche da programmi non scritti in Java.