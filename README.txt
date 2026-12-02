# Calcoli per elettricisti – pacchetto PWA

Contenuto della cartella:
- index.html: l'app
- manifest.webmanifest: nome, colori e icone
- sw.js: fa funzionare l'app anche senza internet
- icon-180.png, icon-192.png, icon-512.png: icone

## 1. Pubblicare (gratis)
L'app deve stare su un indirizzo https, altrimenti il telefono non la installa.

Opzione A – Netlify Drop (la piu semplice, da computer)
1. Decomprimi lo zip.
2. Vai su app.netlify.com/drop e trascina dentro la cartella.
3. Ottieni un link https. Puoi rinominarlo dalle impostazioni del sito.

Opzione B – GitHub Pages
1. Crea un repository pubblico e carica tutti i file nella cartella principale.
2. In Settings > Pages scegli il ramo principale come sorgente.
3. Il link sara del tipo nomeutente.github.io/nomerepository.

I passaggi dei servizi possono cambiare: se qualcosa non torna, segui la loro guida aggiornata.

## 2. Installare sul telefono
Apri il link la prima volta con internet attivo: cosi l'app si salva sul telefono.

Android (Chrome): tre puntini > Installa app (oppure Aggiungi a schermata Home).
iPhone (Safari): tasto Condividi > Aggiungi a Home.

## 3. Aggiornare l'app
Dopo ogni modifica a index.html, apri sw.js e cambia il numero nella prima riga (calcoli-v1 diventa calcoli-v2),
poi ricarica i file sul sito. Senza questo passaggio i telefoni continuano a mostrare la versione vecchia.

## 4. Nota
I calcoli sono indicativi e non sostituiscono il progetto di un tecnico abilitato.
