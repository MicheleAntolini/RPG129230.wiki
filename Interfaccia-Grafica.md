<html>
<body>
<!--StartFragment--><h1>🖥️ Interfaccia Grafica</h1>
<p>L’interfaccia è realizzata con <strong>JavaFX 25</strong>. Le schermate sono state create con <strong>SceneBuilder</strong> e<br>
salvate come file <strong>FXML</strong>; l’aspetto grafico è definito in un unico foglio di stile <strong>CSS</strong>.</p>
<h2>Le schermate</h2>

Schermata | File FXML | Controller | Contenuto
-- | -- | -- | --
Menu principale | MainMenu.fxml | MainMenuController | nome dell’eroe, scelta della classe, caricamento, regole
Regole | HowToPlay.fxml | HowToPlayController | testo con le regole del gioco
Porte | Doors.fxml | DoorsController | stato dell’eroe, le 3 porte con le probabilità, boss, inventario, salvataggio
Battaglia | Battle.fxml | BattleController | vita con barre, effetti attivi, azioni, racconto dei turni
Fontana | Fountain.fxml | FountainController | scelta della statistica da aumentare
Inventario | Inventory.fxml | InventoryController | oggetti equipaggiati, zaino, equipaggiamento


<h2>Come funziona</h2>
<ul>
<li><strong><code>RpgApp</code></strong> è la classe <code>Application</code> di JavaFX: crea la finestra (900×650, minimo 800×600) e,<br>
con <code>showScene(...)</code>, carica un file FXML e lo mostra. La scena viene creata una volta sola e poi<br>
si cambia solo il contenuto, così la finestra mantiene la sua grandezza.</li>
<li>Ogni file FXML indica il suo <strong>controller</strong>. Gli elementi con un <code>fx:id</code> vengono collegati ai campi<br>
<code>@FXML</code> del controller, e i bottoni chiamano i metodi indicati in <em>On Action</em>.</li>
<li>I controller <strong>non contengono regole del gioco</strong>: chiamano i metodi del model (per esempio<br>
<code>game.enterRoom(i)</code> o <code>battle.playerTurn(...)</code>) e aggiornano scritte e bottoni.</li>
<li>Le scelte del giocatore che richiedono una finestra (tipo di attacco, pozione, avvisi) usano<br>
<code>ChoiceDialog</code> e <code>Alert</code> di JavaFX; il metodo <code>RpgApp.styleDialog</code> dà loro lo stile del gioco e le<br>
centra sulla finestra principale.</li>
</ul>
<h2>Stile grafico</h2>
<p>Il file <code>style.css</code> definisce un tema “pietra e muschio” (grigi scuri con accenti verdi):</p>
<ul>
<li>sfondo sfumato su tutte le schermate, testi chiari con un’ombra per renderli leggibili;</li>
<li>bottoni arrotondati, con colori diversi al passaggio del mouse e alla pressione;</li>
<li>classi di stile riutilizzabili: <code>title</code> per i titoli, <code>door</code> per le porte, <code>actions</code> per le file di bottoni;</li>
<li>barre della vita verdi per l’eroe (ambra sotto il 30%) e rosse per il nemico;</li>
<li>stile anche per le finestrelle di dialogo, i campi di testo e le liste.</li>
</ul>
<p>Tutti i testi del gioco sono in inglese.</p>
<!-- notionvc: cdd9c7ad-86b3-43a0-bf38-e0d483a463a6 --><!--EndFragment-->
</body>
</html>