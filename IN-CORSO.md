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
8. SIGILLUM è il progetto personale di Nicholas: ispirato da riferimenti visti, ma identità propria (due mani vere, sigilli in sequenza, maestria, villaggio ora dorata). Niente copie di incantesimi, nomi o ambientazioni altrui. Per ora niente lancio/promozione online: il sito serve a Nicholas per giocare e testare.
9. Pipeline camera/tracciamento collaudata (60 FPS gioco, 25–30 FPS mani, ~17 ms sul PC di Nicholas): non toccarla senza motivo forte e playtest immediato. Le regressioni del 17/12 sono nate da lì.
10. Squadra: Kael, Claude e Codex alla pari quando liberi; Nicholas direttore. Codex non disponibile fino al 19/12/2026.

## Lavori

| Chi | Area | Stato | Note |
|---|---|---|---|
| Kael | Hosting GitHub Pages + prima pubblicazione palestra | FATTO 2026-12-17 | Repo pubblica creata su ok di Nicholas; sito live https://akaoni97.github.io/sigillum/; playtest Nicholas ok (40 FPS gioco / 43 FPS mani / 20 ms) |
| Kael | Mani: orientamento dorso, visibilità solo se rilevate, ottimizzazione tracciamento | FATTO 2026-12-17 | Video playtest Nicholas: FPS gioco 52–61, FPS mani 15, mano ancora palmo-verso-giocatore |
| Kael | Correzione verso mano (dorso inequivocabile, manica su asse polso) + FPS mani (tolto freno invii) | FATTO 2026-12-17 | Regressione: webcam nera all'avvio (richiesta 60 fps), Nicholas non entrava in partita |
| Kael | Riparazione webcam nera: 640×480@30, controllo anti-nero con riprove automatiche, anteprima calibrazione, ingresso con una mano | FATTO 2026-12-17 | Regressione: entrando in partita il video si congelava sul fotogramma |
| Kael | Riparazione anti-freeze: un solo elemento video calibrazione→partita, niente pause, guardiano che riavvia tracciamento/webcam | FATTO 2026-12-17 | Regressione: freeze dopo ~2 s in partita (spostamento video + guardiano) |
| Kael | Ritorno alla pipeline semplice della prima versione funzionante, toppe rimosse, dorso mano mantenuto | FATTO 2026-12-17 | Playtest Nicholas ok: 60 FPS gioco, 25–30 FPS mani, ~17 ms sparando palline veloci |
| Kael | Palmo aperto robusto + HUD ai bordi + suoni incantesimi | FATTO 2026-12-17, playtest pendente | Verso mano «molto meglio» (896632e); palmo classificatore dito per dito con isteresi, barra sigilli in alto, suoni WebAudio per incantesimo (M muto); pubblicato su suo ok; verifica attesa: palmo vero, HUD, ascolto, FPS |
| Kael | Tracciamento preciso (One Euro, vincoli anatomici) + mani umane (pelle, falangi, unghie) + audio anime sintetizzato | FATTO 2026-12-17, playtest pendente | Su richiesta Nicholas (sintetizzati prima, niente file esterni); pipeline camera intoccata; test sintetico tremolio -86%; verifica attesa: precisione percepita, mani, ascolto, FPS |
| Kael | Classificazione pose precisa (angoli 3D world landmarks, palmo/due dita/indice/pugno/pinza/tre dita/corna, Incerto senza mosse) + HUD premium magia (icone, cerchio runico, animazioni) | FATTO 2026-12-18, playtest pendente | Feedback Nicholas: non distingueva palmo da due dita; test sintetico 4200 pose 99,9%, confusione palmo/due dita zero; pipeline camera intoccata; verifica attesa: pose vere, Lettura mani, HUD, FPS |
