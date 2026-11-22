<html>
<body>
<!--StartFragment--><h1>🧠 Responsabilità delle Classi</h1>
<h2>Responsabilità individuate</h2>
<p>Durante la progettazione sono state individuate queste responsabilità, ognuna assegnata a una<br>
classe (o a una piccola gerarchia di classi):</p>

Responsabilità | Chi se ne occupa
-- | --
Rappresentare un personaggio con vita, attacco e difesa, che può subire danni e curarsi | Entity
Far crescere l’eroe (esperienza, livelli, equipaggiamento, fontane) | Adventurer e le sottoclassi Knight, Mage
Rappresentare i nemici, con ricompensa in esperienza, debolezze ed eventuale schivata | Enemy e sottoclassi
Gestire le mosse speciali dei boss | Boss e sottoclassi
Descrivere un oggetto, il suo bonus e come si equipaggia | Item e sottoclassi
Tenere gli oggetti equipaggiati, lo zaino e le pozioni | Inventory
Svolgere un combattimento a turni | Battle
Generare porte e stanze, e far avanzare i livelli | Door, Level, Dungeon
Creare un oggetto casuale adatto all’eroe | Chest
Tenere insieme lo stato di una partita e le sue regole generali | Game
Produrre numeri casuali | RandomSource (interfaccia), DiceRoller, Dice
Salvare e caricare una partita | GameRepository (interfaccia), JsonGameRepository, FileGameRepository, ClassNameAdapterFactory
Gestire finestra e cambio di schermata | RpgApp
Collegare ogni schermata al model | i controller (MainMenuController, DoorsController, …)


<h3>Risorse</h3>
<p>Nella cartella <code>src/main/resources/it/unicam/cs/mpgc/rpg129230/view</code> ci sono le schermate<br>
(<code>MainMenu.fxml</code>, <code>Doors.fxml</code>, <code>Battle.fxml</code>, <code>Fountain.fxml</code>, <code>Inventory.fxml</code>, <code>HowToPlay.fxml</code>)<br>
e il foglio di stile <code>style.css</code>.</p>
<!-- notionvc: b23cfffa-713d-44a3-b12b-78b11692a53b --><!--EndFragment-->
</body>
</html>