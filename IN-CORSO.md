# IN-CORSO — SIGILLUM

Registro di coordinamento per chi lavora alla repo (Nicholas, Kael, Claude, Codex: tutti alla pari).

## Regole

1. Prima di lavorare: `git pull` e leggere questo file.
2. Prenotare la propria area con una riga qui sotto e pushare la prenotazione prima di modificare il codice.
3. Mai lavoro parallelo sulla stessa area. `index.html` è il sorgente unico del gioco: una persona alla volta.
4. `main` è sempre la versione giocabile pubblicata su GitHub Pages.
5. Nessuna pubblicazione, release o post social senza il «pubblica» esplicito di Nicholas, ogni volta.
6. Mai dichiarare verificato ciò che non è stato provato: segnare NOT VERIFIED / MANUAL TEST REQUIRED. Il giudizio vero è il playtest di Nicholas su PC con webcam.
7. Niente asset esterni senza l'ok di Nicholas (licenza e stile verificati prima).

## Lavori

| Chi | Area | Stato | Note |
|---|---|---|---|
| Kael | Hosting GitHub Pages + prima pubblicazione palestra | FATTO 2026-12-17 | Repo pubblica creata su ok di Nicholas; sito live https://akaoni97.github.io/sigillum/; playtest Nicholas ok (40 FPS gioco / 43 FPS mani / 20 ms) |
| Kael | Mani: orientamento dorso, visibilità solo se rilevate, ottimizzazione tracciamento | FATTO 2026-12-17 | Video playtest Nicholas: FPS gioco 52–61, FPS mani 15, mano ancora palmo-verso-giocatore |
| Kael | Correzione verso mano (dorso inequivocabile, manica su asse polso) + FPS mani (tolto freno invii) | FATTO 2026-12-17 | Regressione: webcam nera all'avvio (richiesta 60 fps), Nicholas non entrava in partita |
| Kael | Riparazione webcam nera: 640×480@30, controllo anti-nero con riprove automatiche, anteprima calibrazione, ingresso con una mano | FATTO 2026-12-17 | Regressione: entrando in partita il video si congelava sul fotogramma |
| Kael | Riparazione anti-freeze: un solo elemento video calibrazione→partita, niente pause, guardiano che riavvia tracciamento/webcam | FATTO 2026-12-17 | Regressione: freeze dopo ~2 s in partita (spostamento video + guardiano) |
| Kael | Ritorno alla pipeline semplice della prima versione funzionante, toppe rimosse, dorso mano mantenuto | FATTO 2026-12-17, playtest pendente | Pubblicato su ok di Nicholas; verifica attesa: video scorrevole oltre i 2 s, dorso, FPS |
