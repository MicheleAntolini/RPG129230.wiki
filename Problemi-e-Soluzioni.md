<html>
<body>
<!--StartFragment--><h1>⚠️ Problemi e Soluzioni</h1>
<p>Alcuni dei problemi incontrati durante lo sviluppo e come sono stati risolti.</p>

Problema | Causa | Soluzione
-- | -- | --
Il bonus del 30% sulla debolezza non aveva effetto | Divisione tra interi: 130 / 100 vale 1 | Moltiplicare prima e dividere dopo: damage * 130 / 100
Nemici senza debolezza ricevevano comunque il bonus con armi senza affinità | null == null è vero | Controllo aggiuntivo attackAffinity != null
La barriera del Demone si riattivava a ogni turno | Mancava un controllo sullo stato | Flag barrierActive: la barriera si attiva una volta sola
La barriera del Demone dimezzava i danni dopo averli già applicati | Ordine sbagliato delle istruzioni | Prima si calcola il danno ridotto, poi si chiama super.takeDamage
Cambiando collana ci si poteva curare | Equipaggiare una collana riportava la vita al massimo | La vita cambia solo della differenza tra il bonus vecchio e quello nuovo
Lo stordimento non bloccava le mosse dei boss | Il controllo dello stordimento era dopo quello della mossa speciale | Il controllo è stato spostato all’inizio del turno del nemico
Una pozione equipaggiata restava anche nello zaino | Mancava la rimozione dallo zaino | equipPotion sposta la pozione invece di copiarla
Gioco sbilanciato tra le due classi | Statistiche iniziali e crescita scelte a occhio | Simulazioni di migliaia di partite per regolare statistiche, esperienza e attacchi speciali (circa 50% di vittorie usando solo l’attacco base)
Scritte e barre della vita tagliate o spostate | Misure fisse in SceneBuilder; la barra era diventata la “grafica” della Label | Misure lasciate al CSS; barra spostata come elemento separato sotto la Label
Il JSON non sa di che classe è un oggetto (un Item può essere una Sword) | Il formato salva solo i valori | ClassNameAdapterFactory salva anche il nome della classe reale
Su GitHub i package avevano ancora le maiuscole | Windows non distingue maiuscole e minuscole e Git non ha visto la rinomina | Rinomina in due passaggi con git mv
./gradlew non partiva dalla cartella principale del repository | Il progetto era in una sottocartella | Progetto spostato nella cartella principale, gradlew reso eseguibile


<!-- notionvc: 902b27de-1e8e-4b26-a156-cd995e84dd4b --><!--EndFragment-->
</body>
</html>