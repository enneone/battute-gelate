# Registro Dati alla mano

## 22 novembre 2026: lancio della nuova direzione
- Nuova identità: nome "Dati alla mano", foto profilo "d" lime (`output/foto-profilo-A.png`), colori lime #C8FF2E e corallo #FF5B4A su nero, font Big Shoulders, Geist Mono, Instrument Serif, Outfit.
- Template: classifica3d, hype, punti, asse, countdown, barre, copertina. Tutti a 60 fps.
- Programmati: 22/11 12:30 D02 GTA VI incasso (gaming) · 18:30 D03 GTA VI copie vs paesi (gaming) · 21:15 D01 stipendi Europa (lavoro) · 23/11 12:30 D04 uscita di casa (giovani) · 18:30 D05 GTA VI top 10 voti (gaming) · 21:15 D06 Serie A stipendi (calcio).
- Vecchi post Battute Gelate dal 24 al 26/11 messi in bozza: il rifornimento automatico li sostituisce con Reel nuovi.

## 22 novembre 2026: rifornimento automatico (solo ricerca, come da nota in AUTOMAZIONE.md)
- Controllo Metricool: post del 21/11 pubblicati senza errori; 22 e 23/11 coperti (6 Reel D01-D06). Dal 24/11 solo le vecchie bozze Battute Gelate (12:30 e 19:30, draft: true), che non contano.
- Scritti in `contenuti.json` 15 Reel nuovi (D07-D21) con `frasi`, per gli slot dal 24 al 28/11. **Non renderizzati e non programmati**: li fa la sessione principale con i template nuovi.
- Piano slot (id · template · pubblico):
  - 24/11: 12:30 D07 affitti città (barre, casa) · 18:30 D08 top 10 Marvel / Doomsday (countdown, cinema) · 21:15 D09 luce in Europa (asse, bollette)
  - 25/11: 12:30 D10 NEET (asse, giovani) · 18:30 D11 spettatori Serie A, Lazio ultima (barre, calcio) · 21:15 D12 ascolti live X Factor (countdown, TV; semifinale giovedì 26)
  - 26/11: 12:30 D13 rincari ottobre ISTAT (barre, cibo) · 18:30 D14 console più vendute (countdown, gaming) · 21:15 D15 ore lavorate OCSE (classifica3d, lavoro)
  - 27/11 (Black Friday): 12:30 D16 prezzo iPhone 18 Pro per paese (classifica3d, tech) · 18:30 D17 gas in Europa (asse, bollette) · 21:15 D18 film più visti in Italia 2026 (barre, cinema)
  - 28/11: 12:30 D19 skipass 2026/27 (classifica3d, viaggi) · 18:30 D20 Spider-Man record 2026 (hype, cinema) · 21:15 D21 inflazione ottobre in Europa (asse, soldi)
- Fonti lette in sessione: Idealista 03/11/2026; The Numbers e Box Office Mojo 22/11; Eurostat 30/10 e Euronews 12/11 (luce e gas); Eurostat NEET 28/05/2026; Transfermarkt 21/11; Sky/ANSA/Sky TG24 (X Factor); ISTAT 17/11; Nintendo IR, Sony via GamingBolt, Wikipedia (console); OCSE via statisticsoftheworld e Wikipedia; apple.com 22/11 e cambio BCE 20/11; Altroconsumo 18/11; Eurostat HICP 18/11.
- Da ricontrollare prima del render: D11 (Transfermarkt si aggiorna dopo ogni giornata), D16 (prezzi Apple possono cambiare col Black Friday), D18/D20 (incassi in aggiornamento).
- Scartati perché non verificabili oggi: tredicesima 2026 (stime non ancora uscite, quelle trovate erano del 2025), spesa di Natale per paese (nessuna indagine 2026 con dati per paese), Hunger Games (weekend non ancora definitivo). I template `punti` e `hype` non reggono percentuali o valori non in dollari: per Black Friday e regali di Natale servirebbe un template adatto.
- Statistiche ultimi 14 giorni (contenuti vecchi Battute Gelate, i Reel dati non sono ancora usciti): migliore la pressa idraulica del 21/11 (1.399 visualizzazioni, 63,9% oltre i 3 secondi); quasi zero condivisioni, salvataggi e commenti su tutto. Lezione applicata: movimento forte dal primo fotogramma e gancio con un numero; domande finali facili da commentare (SÌ/NO, la tua squadra, il tuo affitto).

## 22 novembre 2026 (mezzogiorno): render e programmazione 24-28/11
- Renderizzati D07-D21 e P03-P07 (60 fps, musica e suoni). Controllati i fotogrammi di tutti i Reel.
- Corretti i template prima del render: la 4ª frase non compariva in 13 Reel (ora `asse` e `barre` ne mostrano 4; `countdown` e `classifica3d` legano ogni frase a una voce con `frasi_at`); suffisso del countdown che andava a capo; nel countdown la riga del primo si sovrapponeva al secondo per un attimo; barre che si adattano al numero di voci (righe più alte, nomi lunghi rimpiccioliti, spazio per l'etichetta del valore); scala di `asse` abbassata sotto il gancio; in `classifica3d` etichette del focus e del primo non più sovrapposte quando sono vicine.
- D11: tolta dal gancio e dalla didascalia "Lazio prima in classifica" (dopo la 12ª giornata può cambiare prima del 25/11); nuovo gancio "Inter 75mila a partita, la Lazio 10mila". D19: "+33% in cinque stagioni" confermato da Teleborsa 18/11/2026 (dati Altroconsumo).
- Programmati su Metricool (blogId 7845959), 4 al giorno, nessuna bozza rimasta:
  - 24/11: 12:30 D07 affitti · 15:00 P03 pressa frutta · 18:30 D08 Marvel · 21:15 D09 luce
  - 25/11: 12:30 D10 NEET · 15:00 P04 pressa uovo · 18:30 D11 stadi Serie A · 21:15 D12 X Factor
  - 26/11: 12:30 D13 rincari · 15:00 P05 pressa smartphone · 18:30 D14 console · 21:15 D15 ore lavorate
  - 27/11: 12:30 D16 iPhone · 15:00 P06 pressa budino · 18:30 D17 gas · 21:15 D18 film 2026
  - 28/11: 12:30 D19 skipass · 15:00 P07 pressa mix · 18:30 D20 Spider-Man · 21:15 D21 inflazione
- Video dal commit ff6aaaa (24/11) e 4d27b07 (dal D11 in poi).
- Prossimo rifornimento: dal 29/11. Prima analisi vera dei Reel di dati appena escono i primi (22-23/11).

## 22 novembre 2026 (pomeriggio): nuovo marchio Che Numeri
- Su richiesta dell'utente: nome **Che Numeri** (@che_numeri), logo con la scritta minuscola "che numeri!" in Bricolage Grotesque (scelto tra varie proposte), foto profilo `output/che-numeri-foto-arancio.png`.
- Colori: tre temi alternati post dopo post (carta, arancio, nero) al posto di nero e lime. Fonti per la scelta: palette Pinterest 2026 (Persimmon, Cool Blue) e Pantone 2026 Cloud Dancer. Orari: 12:30 carta, 15:00 nero (pressa), 18:30 carta, 21:15 arancio; l'hype sempre nero.
- Copertine nuove: etichetta dell'argomento, icona grande, numero e titolo, così il tema si capisce dalla griglia.
- Nuovo formato **sfida** alle 18:30 (Italia contro Germania, Spagna, Francia, Grecia) con dati già verificati in sessione (OCSE stipendi 2024 e ore 2025, Eurostat casa 2025, luce 1° sem. 2026, NEET 2025, inflazione ottobre 2026).
- Domanda finale: l'etichetta "Scrivi…" non copre più le parole (prima succedeva in 14 Reel su 28, tutte le presse comprese).
- Calendario rifatto: 23/11 S01, 24/11 S04, 25/11 S02, 26/11 S03 alle 18:30; D05, D08, D11 e D14 spostati al 29/11-1/12; il 28/11 D21 alle 18:30 e D20 (hype, nero) alle 21:15. D02 delle 12:30 di oggi è uscito ancora col vecchio marchio.
- Aggiornato anche il testo del controllo automatico del mattino (nome, 4 Reel al giorno, sfida, analisi ogni giorno).
- Nome utente definitivo indicato dall'utente: **@che_numeri** (nella chiusura di ogni video). Tutti i Reel ancora da pubblicare rifatti con questo nome.
- Nuovo formato **spiegone** (template `spiegone`), sul modello del Reel di @fuoriditarget indicato dall'utente (McDonald's e "Mamma ho perso l'aereo", 33.238 riproduzioni). Primo: SP01 Black Friday (Altroconsumo, indagine ottobre 2026 su 2.017 italiani, via Affaritaliani 12/11/2026: 83% vuole comprare, budget medio 246 €, solo l'1,4% sa cosa deve mostrare un vero sconto; 35% nel 2025 ha comprato cose non previste o sforato il budget), il 26/11 alle 21:15. D15 (ore lavorate) spostato al 30/11 alle 21:15.
- Calendario finale su Metricool (tutti i video rifatti con marchio Che Numeri e @che_numeri; commit e03f51e, c02f1df, cbb03a3, fcaee94):
  - 22/11: 15:00 P01 · 18:30 D03 · 21:15 D01
  - 23/11: 12:30 D04 · 15:00 P02 · 18:30 S01 Italia-Germania · 21:15 D06
  - 24/11: 12:30 D07 · 15:00 P03 · 18:30 S04 Italia-Grecia · 21:15 D09
  - 25/11: 12:30 D10 · 15:00 P04 · 18:30 S02 Italia-Spagna · 21:15 D12
  - 26/11: 12:30 D13 · 15:00 P05 · 18:30 S03 Italia-Francia · 21:15 SP01 Black Friday
  - 27/11: 12:30 D16 · 15:00 P06 · 18:30 D17 · 21:15 D18
  - 28/11: 12:30 D19 · 15:00 P07 · 18:30 D21 · 21:15 D20
  - 29/11: 12:30 D05 · 21:15 D11 — 30/11: 12:30 D08 · 21:15 D15 — 1/12: 12:30 D14 (gli altri slot li riempie il rifornimento automatico)
- Countdown: il riquadro del primo classificato usava ancora il verde lime (colore impostato da JavaScript, che `recolor()` non traduce): ora usa `var(--top)`. Regola: nei template i colori impostati da JavaScript vanno scritti come variabili CSS (`var(--top)`, `var(--ink)`, `var(--foc)`).
- 22/11 pomeriggio, su richiesta dell'utente: spiegone in più su GTA 6 (SP02, tema nero, sfondo disegnato "vice", icone per punto, nessuna immagine ufficiale per scelta dell'utente) programmato oggi alle 20:00. Fonti: GamesRadar 14/10/2026, TechCrunch 5/12/2023, Take-Two 20/11/2026 e Q2 FY27.

## 23/11/2026 (controllo automatico del mattino)
- Post del 22/11 (D02, P01, D03, SP02, D01) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 152 visualizzazioni; pressa P01 1.513 (67,9% oltre 3 s), quasi 10 volte la mediana; i 3 Reel su GTA 6 dello stesso giorno 141-230; D01 stipendi 114 (18,3% oltre 3 s).
- Cambiato in base ai dati: **pressa a 2 slot al giorno**. Programmati P08 "Chi resiste più a lungo?" (29/11 15:00, nero) e P09 "Qualcuno si salva?" (29/11 18:30, carta, seconda pressa al posto della sfida). Template `pressa` corretto ("E infine…" solo sull'ultimo oggetto). Mai più di un Reel sullo stesso tema caldo nello stesso giorno.
- Video dal commit a7fd43c. Calendario pieno fino al 29/11 (4 Reel al giorno); 30/11 e 1/12 parziali, li completa il prossimo rifornimento.

## 24/11/2026 (controllo automatico del mattino)
- Post del 23/11 (D04, P02, S01, D06) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 144 visualizzazioni. P01 pressa 1.517; D03 GTA 6 copie salita a 454 (3,2 volte la mediana); P02 pressa Natale solo 147 (ma 54,7% oltre 3 s, la migliore tenuta del 23/11); S01 sfida 136, D04 140, D06 115.
- Cambiato in base ai dati: **D05 (GTA 6 voti) anticipato al 26/11 12:30** come seguito di D03 entro 2 giorni, scambiato con D13 (rincari, ora 29/11 12:30). Pressa confermata a 2 slot ma con ganci "a scommessa" e un oggetto che si rompe in apertura; se 3 presse di fila restano sotto 300, la seconda pressa torna sfida o dati.
- Programmati (video dal commit b65e9db): 30/11 15:00 P10 "Indovina chi si rompe" (nero) · 30/11 18:30 P11 "Ne resiste almeno uno?" (carta) · 1/12 15:00 P12 "Fai la tua scommessa" (nero) · 1/12 18:30 P13 "Chi arriva fino alla fine?" (carta).
- Calendario pieno fino al 30/11 (4 Reel al giorno). 1/12: manca solo il 21:15 (spiegone, lo fa il prossimo rifornimento).

## 25/11/2026 (controllo automatico del mattino)
- Post del 24/11 (D07, P03, S04, D09) tutti pubblicati, nessuno in errore; quelli di oggi (D10, P04, S02, D12) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 142. P03 pressa 136 ma 72,4% oltre 3 s (tenuta record); S04 124, D07 121, D09 luce 104 (il più basso). Seconda pressa di fila sotto 300: se anche P04 resta sotto, dal 2/12 la seconda pressa delle 18:30 torna sfida o dati.
- Programmato (video dal commit 938ea3c): 1/12 21:15 **SP03 spiegone regali di Natale** (arancio; mUp Research per Facile.it, 2.012 interviste, 28/10-1/11/2026: 6 regali a testa contro 7 nel 2025, 4,6 milioni già comprati a inizio novembre, 5,1 milioni aspettano la tredicesima, budget 316 €).
- Calendario pieno fino al 1/12 (4 Reel al giorno). Prossimo rifornimento: dal 2/12.

## 26/11/2026 (controllo automatico del mattino)
- Post del 25/11 (D10, P04, S02, D12) tutti pubblicati, nessuno in errore; quelli di oggi (D05, P05, S03, SP01) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 139. S02 Italia-Spagna 155 (47,8% oltre 3 s, la sfida migliore), P04 pressa 150 (66,9%), D10 NEET 129, D12 X Factor 14 dopo poche ore (tema TV debole, da ricontrollare).
- Cambiato in base ai dati: **terza pressa di fila sotto 300 → dal 2/12 la seconda pressa delle 18:30 torna sfida.** Test del template `punti` fuori dal gaming (D22). Template `punti`: il contatore mostra il valore esatto a fine riempimento.
- Programmati (video dal commit e101221), tutti il 2/12:
  - 12:30 **D22 italiani all'estero** (punti, carta, pubblico casa e giovani): Migrantes RIM 2026, 6.630.284 iscritti AIRE al 1/1/2026 (3,1 milioni nel 2006); Eurostat popolazione regioni 1/1/2025: sarebbero la 2ª regione dopo la Lombardia.
  - 15:00 **P14 pressa** "Scommetti su chi si salva" (nero): lattina, anguria, pallina dell'albero, pallina antistress, cellulare.
  - 18:30 **S05 Italia-Portogallo** (sfida, carta, 1-5): solo Eurostat (uscita di casa 2025, NEET 2025, luce e gas famiglie 1° sem. 2026, inflazione ottobre 2026, livello dei prezzi 2025).
  - 21:15 **SP04 spiegone ristoranti** (arancio, pubblico cibo e prezzi): TradeLab 1° sem. 2026 via Ristoranti Web/Vinetur (+3,2% locali sopra 35 €, settore -0,6%, fascia media -2/3%, 52% delle visite a cena, pizzerie +0,6%).
- Calendario pieno fino al 2/12 (4 Reel al giorno). Prossimo rifornimento: dal 3/12.

## 27/11/2026 (controllo automatico del mattino)
- Post del 26/11 (D05, P05, S03, SP01) tutti pubblicati, nessuno in errore; quelli di oggi (D16, P06, D17, D18) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 138. P05 pressa 152 (71,5% oltre 3 s), D05 GTA 6 voti 128 (30,5%), S03 Italia-Francia 123; D12 X Factor salito solo a 58 (tema TV sotto la metà della mediana).
- Cambiato in base ai dati: niente TV fino alla finale di X Factor; gaming in pausa dopo D14 (1/12); primo pareggio nella sfida (Italia-Romania 3-3) dopo il 1-5 del Portogallo; nuovo tema viaggi; terzo spiegone della settimana su un tema di tutti (negozi).
- Programmati (video dal commit bd23f50), tutti il 3/12:
  - 12:30 **D23 vacanze** (asse, carta, pubblico viaggi): Eurostat EU-SILC 2025, 35,7% degli italiani non può permettersi una settimana di vacanza (UE 27,5%, Svezia 12,4%, Romania 61,4%).
  - 15:00 **P15 pressa** "Cosa resiste stavolta?" (nero): uovo, budino, lattina, pallina dell'albero, cellulare.
  - 18:30 **S06 Italia-Romania** (sfida, carta, 3-3): solo Eurostat (stipendio netto 2025 in PPS, uscita di casa 2025, NEET 2025, luce e gas famiglie 1° sem. 2026, inflazione ottobre 2026).
  - 21:15 **SP05 spiegone negozi** (arancio, pubblico città e consumi): Confesercenti, Assemblea 2026 via AGI 14/10/2026 (140 mila attività sparite 2019-2025, oltre mille comuni senza alimentari, quasi 3 chiusure per apertura nel 2026, 16,7 miliardi tolti alle economie locali).
- Calendario pieno fino al 3/12 (4 Reel al giorno). Prossimo rifornimento: dal 4/12.

## 28/11/2026 (controllo automatico del mattino)
- Post del 27/11 (D16, P06, D17, D18) tutti pubblicati, nessuno in errore; quelli di oggi (D19, P07, D21, D20) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 139. D16 iPhone 173 (classifica3d, 46,1% oltre 3 s: il miglior Reel di dati dal 23/11), P06 pressa 140 (60,6%), D18 film 140 (15,9%), D17 gas 115. SP01 Black Friday fermo a 25 (4,8% oltre 3 s).
- Cambiato in base ai dati: spiegone sotto osservazione (il 4/12 alle 21:15 va un Reel di dati, la settimana ha già 3 spiegoni); nuovo test classifica3d con un primato italiano; sfida vinta dall'Italia dopo 1-5 e 3-3; template `asse` con le etichette che non tagliano più la linea della media.
- Programmati (video dal commit ad8ca23), tutti il 4/12:
  - 12:30 **D24 auto** (classifica3d, carta, pubblico auto e città): Eurostat road_eqs_carhab 2025, Italia 709 auto ogni 1.000 abitanti, prima in UE (media UE 584, Germania 593, Lettonia 435).
  - 15:00 **P16 pressa** "Quanti ne sopravvivono?" (nero): smartphone, pallina antistress, anguria, budino, cellulare.
  - 18:30 **S07 Italia-Bulgaria** (sfida, carta, 4-2 per l'Italia): solo Eurostat (stipendio netto 2025 in PPS, uscita di casa 2025, speranza di vita 2024, NEET 2025, luce famiglie 1° sem. 2026, inflazione ottobre 2026).
  - 21:15 **D25 prezzo del cibo** (asse, arancio, pubblico cibo e prezzi): Eurostat prc_ppp_ind 2024, Italia 104 (UE = 100), Germania 102,9, Spagna 94,6, Danimarca 119,3.
- Calendario pieno fino al 4/12 (4 Reel al giorno). Prossimo rifornimento: dal 5/12.

## 29/11/2026 (controllo automatico del mattino)
- Post del 28/11 (D19, P07, D21, D20) tutti pubblicati, nessuno in errore; quelli di oggi (D13, P08, P09, D11) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 139. P07 pressa 145 (65,4% oltre 3 s, primo salvataggio da P01), D20 Spider-Man 128 (33,6%), D21 inflazione 117 (solo 20,4%: gancio senza numeri), D19 skipass 109 (39,8%). D16 iPhone sale a 173.
- Cambiato in base ai dati: ganci dei Reel di dati sempre con un numero o un contrasto netto (dopo D21); tredicesima scartata perché i dati 2026 non sono ancora usciti; sfida persa dall'Italia dopo il 4-2 sulla Bulgaria; 21:15 su un tema stagionale invece di un quarto spiegone; template `classifica3d` con i decimali (campo `dec`).
- Programmati (video dal commit f82c69c), tutti il 5/12:
  - 12:30 **D26 laureati** (classifica3d, carta, pubblico giovani e studio): Eurostat edat_lfse_03 2025, 25-34 anni con istruzione terziaria: Italia 31,1%, penultima in UE (Romania 23,0%, media UE 44,8%, Irlanda 66,8%).
  - 15:00 **P17 pressa** "Indovina prima del crack" (nero): pomodoro, pallina antistress, panettone, smartphone, cellulare.
  - 18:30 **S08 Italia-Polonia** (sfida, carta, 2-4): solo Eurostat (stipendio netto 2025 in PPS, uscita di casa 2025, speranza di vita 2024, NEET 2025, luce famiglie 1° sem. 2026, inflazione ottobre 2026).
  - 21:15 **D27 freddo in casa** (asse, arancio, pubblico casa e bollette): Eurostat ilc_mdes01 2025, non riesce a scaldare la casa: Italia 8,6% (UE 8,8%), Spagna 15,9%, Grecia 18,1%, Finlandia 2,6%.
- Calendario pieno fino al 5/12 (4 Reel al giorno). Prossimo rifornimento: dal 6/12.

## 30/11/2026 (controllo automatico del mattino)
- Post del 29/11 (D13, P08, P09, D11) tutti pubblicati, nessuno in errore; quelli di oggi (Marvel incassi, due presse, ore lavorate) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 139. D11 Lazio 137 (29,5% oltre 3 s), P09 pressa carta 133 (60,5%), P08 pressa 130 (55,1%), D13 rincari solo 86 (19,2%). Migliori sempre P01 pressa (1.522), D03 GTA 6 copie (462), D16 iPhone (173).
- Cambiato in base ai dati: inflazione e rincari in pausa (D21 e D13 sotto la mediana e sotto il 21% oltre 3 s); il 6/12 un tema dove l'Italia perde e uno dove vince; sfida vinta dall'Italia dopo il 2-4 con la Polonia, su 5 round (tolto il NEET, già in 7 sfide); template `classifica3d` con l'etichetta del focus che sale sopra quella del primo quando le colonne sono quasi alte uguali.
- Programmati (video dal commit af501a4), tutti il 6/12:
  - 12:30 **D28 acquisti online** (asse, carta, pubblico shopping e tecnologia): Eurostat isoc_ec_ib20 2025, persone 16-74 anni con almeno un acquisto online in 12 mesi: Italia 56,2%, penultima in UE (Bulgaria 51,2%, media UE 73,6%, Irlanda 95,1%).
  - 15:00 **P18 pressa** "Chi crolla per primo?" (nero): lattina, pallina antistress, uovo, budino, cellulare.
  - 18:30 **S09 Italia-Croazia** (sfida, carta, 3-2 per l'Italia): solo Eurostat (stipendio netto 2025 in PPS, uscita di casa 2025, speranza di vita 2024, luce famiglie 1° sem. 2026, inflazione ottobre 2026).
  - 21:15 **D29 turisti stranieri** (classifica3d, arancio, pubblico viaggi): Eurostat tour_occ_ninat 2025, notti di non residenti in strutture ricettive: Italia 301,6 milioni, seconda in UE dietro la Spagna (328,9), Francia 150,8.
- Calendario pieno fino al 6/12 (4 Reel al giorno). Prossimo rifornimento: dal 7/12.

## 01/12/2026 (controllo automatico del mattino)
- Post del 30/11 (Marvel incassi, due presse, ore lavorate) tutti pubblicati, nessuno in errore; quelli di oggi (console, due presse, spiegone regali di Natale) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 138. Marvel incassi 200 (42,7% oltre 3 s, una condivisione): miglior Reel di dati dal 22/11. Pressa 15:00 150 (60,3%), pressa 18:30 126, ore lavorate 113.
- Cambiato in base ai dati: cinema da riproporre in settimana (Avengers: Doomsday il 18/12, serve un dato verificato); il 7/12 un tema dove l'Italia perde e uno dove vince; sfida persa dall'Italia dopo il 3-2 sulla Croazia; spiegone deciso dopo i dati di SP03; tredicesima 2026 ancora senza dati CGIA.
- Programmati (video dal commit ba22a97), tutti il 7/12:
  - 12:30 **D30 lavoro da casa** (asse, carta, pubblico lavoro): Eurostat lfsa_ehomp 2025, occupati 20-64 anni che lavorano abitualmente da casa: Italia 2,7%, quartultima in UE (media UE 8,9%, Germania 13,3%, Finlandia 20,9%).
  - 15:00 **P19 pressa** "Chi tiene botta?" (nero): pomodoro, budino, lattina, smartphone, cellulare.
  - 18:30 **S10 Italia-Austria** (sfida, carta, 2-4): solo Eurostat (stipendio netto 2025 in PPS, uscita di casa 2025, speranza di vita 2024, luce famiglie 1° sem. 2026, inflazione ottobre 2026, laureati 25-34 anni 2025).
  - 21:15 **D31 speranza di vita** (classifica3d, arancio, pubblico salute): Eurostat demo_mlexpec 2024, Italia 83,7 anni, terza in UE dietro Spagna (84,0) e Svezia (83,8); media UE 81,5, Bulgaria 75,8.
- Fonti lette in sessione: API Eurostat (yth_demo_030, earn_nt_net, demo_mlexpec, nrg_pc_204, prc_hicp_minr, edat_lfse_03, lfsa_ehomp).
- Calendario pieno fino al 7/12 (4 Reel al giorno). Prossimo rifornimento: dall'8/12.

## 02/12/2026 (controllo automatico del mattino)
- Post del 1/12 (console, due presse, spiegone regali di Natale) tutti pubblicati, nessuno in errore; quelli di oggi (italiani all'estero, pressa, Italia-Portogallo, ristoranti) in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 137. SP03 regali di Natale solo 7 visualizzazioni (20% oltre 3 s, 1,6 s di visione media); pressa 15:00 143 (62,1%), pressa 18:30 137, console 127. Marvel incassi sale a 230.
- Cambiato in base ai dati: **spiegone in pausa fino al 15/12** (SP01 25, SP03 7; la condizione di ieri, SP03 sopra 100, non è stata raggiunta; se domani risale, la pausa si ritira); 12:30 su gaming, il tema che rende di più (media 203); sfida vinta dall'Italia dopo il 2-4 con l'Austria; template `barre` con il campo `dec`.
- Programmati (video dal commit 1b41f94), tutti l'8/12:
  - 12:30 **D32 gioco dell'anno** (barre, carta, pubblico gaming): Metacritic al 2/12, i 6 candidati GOTY ai Game Awards 2026 (Sky TG24, 18/11): GTA VI 99, Zelda: Ocarina of Time (remake) 95, Resident Evil Requiem 89, Phantom Blade Zero 88, 007 First Light 87, Control Resonant 83.
  - 15:00 **P20 pressa** "Chi esce intero?" (nero): panettone, anguria, pallina di Natale, smartphone, cellulare.
  - 18:30 **S11 Italia-Slovacchia** (sfida, carta, 3-2 per l'Italia): solo Eurostat (stipendio netto 2025 in PPS 28.496 contro 21.361, uscita di casa 2025 30,2 contro 30,9, speranza di vita 2024 83,7 contro 78,4, luce famiglie 1° sem. 2026 31,4 contro 19,9, inflazione ottobre 2026 5,6 contro 2,9).
  - 21:15 **D33 casa di proprietà** (asse, arancio, pubblico casa): Eurostat ilc_lvho02 2025, Italia 77,1% (media UE 68,5%), Germania 47,2% ultima, Slovacchia 93,8% prima.
- Fonti lette in sessione: API Eurostat (yth_demo_030, earn_nt_net, demo_mlexpec, nrg_pc_204, prc_hicp_minr, edat_lfse_03, ilc_lvho02), pagine Metacritic dei 6 giochi, Sky TG24 sulle nomination.
- Calendario pieno fino all'8/12 (4 Reel al giorno). Prossimo rifornimento: dal 9/12.

## 03/12/2026 (controllo automatico del mattino)
- Post del 2/12 (italiani all'estero, pressa, Italia-Portogallo, ristoranti) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 137. D22 italiani all'estero 136 con 2 condivisioni e 1 salvataggio (primo Reel con interazioni); pressa 135 (52,8%); Italia-Portogallo 121; **SP04 ristoranti (spiegone) 3**. SP03 risale solo a 30.
- Cambiato in base ai dati: **spiegone fuori dal piano fino al 15/12** e **SP05 negozi di stasera (3/12 21:15) sostituito** con D34 Steam record (stesso post Metricool aggiornato, nuovo video e copertina); template `hype` con campo `persone` (numeri senza "$"); template `asse` con distacco misurato dall'ultimo quando il focus è il primo; sfida persa dall'Italia (2-4) dopo il 3-2 con la Slovacchia.
- Programmati (video dal commit 29d7f54):
  - 3/12 21:15 **D34 Steam record** (hype, nero, pubblico gaming): SteamDB, picco di utenti connessi insieme 43.505.724 l'11/10/2026 (GamesRadar 12/10/2026), 40.270.997 il 2/3/2025 (GamesRadar), 24.776.635 il 12/12/2020 (PC Gamer).
  - 9/12 12:30 **D35 figli per donna** (classifica3d, carta, pubblico famiglia): Eurostat tps00199 2024, Italia 1,18 (come l'Estonia); meno solo Malta 1,01, Spagna 1,10, Lituania 1,11, Polonia 1,14; Francia 1,61, Bulgaria 1,72.
  - 9/12 15:00 **P21 pressa** "Resiste o esplode?" (nero): pomodoro, pallina antistress, pallina di Natale, anguria, cellulare.
  - 9/12 18:30 **S12 Italia-Irlanda** (sfida, carta, 2-4): solo Eurostat (stipendio netto 2025 in PPS 28.496 contro 34.060, uscita di casa 2025 30,2 contro 26,9, speranza di vita 2024 83,7 contro 83,1, luce famiglie 1° sem. 2026 31,4 contro 38,7, inflazione ottobre 2026 5,6 contro 4,2, laureati 25-34 anni 2025 31,1 contro 66,8).
  - 9/12 21:15 **D36 social network** (asse, arancio, pubblico tecnologia): Eurostat isoc_ci_ac_i 2025, persone 16-74 anni che usano i social: Italia 56,4%, ultima in UE (Germania 59,2%, media UE 67,3%, Danimarca 89,7%).
- Fonti lette in sessione: API Eurostat (tps00199, isoc_ci_ac_i, yth_demo_030, demo_mlexpec, earn_nt_net, nrg_pc_204, prc_hicp_minr, edat_lfse_03), GamesRadar (12/10/2026 e marzo 2025), Kotaku, PC Gamer (12/12/2020).
- Calendario pieno fino al 9/12 (4 Reel al giorno). Prossimo rifornimento: dal 10/12.

## 04/12/2026 (controllo automatico del mattino)
- Post del 3/12 (vacanze, pressa, Italia-Romania, Steam record) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 129. Steam 150 e vacanze 150 i migliori di ieri; pressa 126 (52,5%); Italia-Romania 136.
- Cambiato in base ai dati: seguito di D22 italiani all'estero (unico Reel con condivisioni) con l'angolo destinazioni; gaming la sera dei Game Awards; sfida vinta dall'Italia dopo il 2-4 con l'Irlanda; spiegone resta fuori fino al 15/12.
- Programmati (video dal commit e6bd27b), tutti il 10/12:
  - 12:30 **D37 dove vanno gli espatriati** (barre, carta, pubblico estero e giovani): ISTAT, Migrazioni 2024-2025 (agosto 2026): 109.004 espatri di italiani nel 2025 (-22,7%), Spagna prima meta 12,2%, Germania 11,5%, Svizzera 11,0%, Regno Unito 10,3%.
  - 15:00 **P22 pressa** "Il budino ce la fa anche stavolta?" (nero): panettone, budino, uovo, pallina antistress, cellulare.
  - 18:30 **S13 Italia-Lituania** (sfida, carta, 3-2): solo Eurostat (stipendio netto 2025 in PPS 28.496 contro 23.400, uscita di casa 2025 30,2 contro 22,7, speranza di vita 2024 83,7 contro 77,5, luce famiglie 1° sem. 2026 31,4 contro 21,6, inflazione ottobre 2026 5,6 contro 6,1).
  - 21:15 **D38 Game Awards spettatori** (hype, nero, pubblico gaming): The Game Awards, comunicato 18/12/2025: 171 milioni di livestream stimati nel 2025, 83 nel 2020, 1,9 nel 2014; edizione 2026 il 10/12.
- Fonti lette in sessione: API Eurostat (earn_nt_net, yth_demo_030, demo_mlexpec, nrg_pc_204, prc_hicp_minr, edat_lfse_03), ISTAT report Migrazioni 2024-2025, Euronews 3/8/2026, thegameawards.com.
- Calendario pieno fino al 10/12 (4 Reel al giorno). Prossimo rifornimento: dall'11/12.

## 05/12/2026 (controllo automatico del mattino)
- Post del 4/12 (auto, pressa, Italia-Bulgaria, cibo) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. Italia-Bulgaria ha statistiche ancora a 0 (da rileggere domani).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 136. Pressa 136 (60,2% oltre 3 s); auto 122; cibo 119. Prezzi e spesa restano il tema più debole tra i Reel di dati.
- Cambiato in base ai dati: niente temi prezzi l'11/12; tema caldo soldi con il template `punti` (secondo per resa); tecnologia la sera; sfida persa dall'Italia (1-4) dopo il 3-2 con la Lituania; spiegone resta fuori fino al 15/12. Template `sfida` con "Vincono" per i plurali, template `asse` con campo `distacco_da`.
- Programmati (video dal commit fa1ad29), tutti l'11/12:
  - 12:30 **D39 tredicesime** (punti, carta, pubblico soldi e lavoro): CGIA Mestre, dicembre 2026: 44,2 miliardi netti (58,8 lordi) a quasi 36,4 milioni di persone (16,4 milioni pensionati, 19,9 milioni dipendenti), Irpef 14,5 miliardi; Roma 2,79 milioni di beneficiari, Milano 2,5, Napoli 1,44, Torino 1,4.
  - 15:00 **P23 pressa** "Quale si salva dalla pressa?" (nero): smartphone, pomodoro, pallina di Natale, budino, cellulare.
  - 18:30 **S14 Italia-Paesi Bassi** (sfida, carta, 1-4): solo Eurostat (stipendio netto 2025 in PPS 28.496 contro 35.169, uscita di casa 2025 30,2 contro 23,4, speranza di vita 2024 83,7 contro 81,9, luce famiglie 1° sem. 2026 31,4 contro 24,4, inflazione ottobre 2026 5,6 contro 3,3).
  - 21:15 **D40 intelligenza artificiale** (asse, arancio, pubblico tecnologia): Eurostat isoc_ai_iaiu 2025, persone 16-74 anni che hanno usato l'IA generativa: Italia 19,9%, penultima (Romania 17,8%), media UE 32,7%, Danimarca 48,4%; giovani 16-24: Italia 47,2%, UE 63,8%.
- Fonti lette in sessione: comunicato CGIA "Tredicesime: in arrivo 44,2 miliardi di euro", API Eurostat (isoc_ai_iaiu, earn_nt_net, yth_demo_030, demo_mlexpec, nrg_pc_204, prc_hicp_minr), Eurostat news 10/2/2026, Tgcom24 e Spettacolo.eu su Spotify Wrapped 2026 (non usato: mancano numeri di ascolti).
- Calendario pieno fino all'11/12 (4 Reel al giorno). Prossimo rifornimento: dal 12/12.

## 06/12/2026 (controllo automatico del mattino)
- Post del 5/12 (laurea, pressa, Italia-Polonia, freddo in casa) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- **Anomalia**: S07 Italia-Bulgaria (4/12) e S08 Italia-Polonia (5/12) sono pubblicate (link al Reel presente) ma Metricool dà statistiche a 0 su tutto; le altre sfide hanno 109-156. File video identici nel formato a S06 (136). Da ricontrollare domani insieme a S09 Croazia.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 134. Freddo in casa 146 il migliore di ieri; laurea 118 (55,1%); pressa 116 (58,1%).
- Cambiato in base ai dati: cinema la sera (Marvel 230 il miglior Reel di dati recente) con Avengers: Doomsday a 4 giorni dall'uscita; casa a pranzo (146 ieri); sfida vinta dall'Italia dopo l'1-4 con i Paesi Bassi; spiegone resta fuori fino al 15/12.
- Programmati (video dal commit 418859a), tutti il 12/12:
  - 12:30 **D41 prezzi delle case** (asse, carta, pubblico casa): Eurostat prc_hpi_a 2025, base 2015 = 100: Italia 116,2 (penultima), Finlandia 99,0, media UE 161,9, Spagna 180,6, Portogallo 263,9, Ungheria 366,6 (provvisorio).
  - 15:00 **P24 pressa** "Tu su chi punti?" (nero): anguria, smartphone, budino, uovo, cellulare.
  - 18:30 **S15 Italia-Belgio** (sfida, carta, 3-2): solo Eurostat (stipendio netto 2025 in PPS 28.496 contro 31.250, uscita di casa 2025 30,2 contro 26,2, speranza di vita 2024 83,7 contro 82,4, luce famiglie 1° sem. 2026 31,4 contro 35,8, prezzi delle case 2015-2025 +16,2% contro +44,9%).
  - 21:15 **D42 Avengers: Doomsday** (hype, nero, pubblico cinema): Boxoffice Pro previsione al 27/11/2026 370-400 mln $ al debutto in Nord America (stima); Box Office Mojo: Brand New Day 360,1 mln $ (record), Infinity War 257,7; in Italia dal 16/12 (Napolike 5/10/2026).
- Fonti lette in sessione: API Eurostat (prc_hpi_a, earn_nt_net, yth_demo_030, demo_mlexpec, nrg_pc_204, nrg_pc_202, prc_hicp_minr), Boxoffice Pro Long Range Forecast, Box Office Mojo top opening weekends, Napolike.
- Calendario pieno fino al 12/12 (4 Reel al giorno). Prossimo rifornimento: dal 13/12.

## 07/12/2026 (controllo automatico del mattino)
- Post del 6/12 (acquisti online, pressa, Italia-Croazia, turisti stranieri) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- **Problema sfide**: Italia-Croazia (6/12) a 0 in Metricool come Bulgaria (4/12) e Polonia (5/12); la pagina Instagram del Reel segna 1 sola riproduzione dopo 14 ore. Gli altri Reel degli stessi giorni fanno 107-150: Instagram non distribuisce più le sfide. Utente avvisato con notifica (controllare Stato dell'account).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 130. Pressa 128 ieri (50,9%), acquisti online 121, turisti 117 (classifica3d, 34,3%).
- Cambiato in base ai dati: **sfida fuori dal piano per una settimana** (dal 13/12 al 19/12: 18:30 a un Reel di dati); le sfide già programmate dal 7 al 12/12 restano in attesa della decisione dell'utente. Calcio alle 18:30, gaming in `hype` la sera, viaggi a pranzo.
- Programmati (video dal commit a3821ed), tutti il 13/12:
  - 12:30 **D43 aeroporti** (classifica3d, carta, pubblico viaggi): Assaeroporti 2025 (via Italiavola 4/2/2026): Fiumicino 51,3 milioni di passeggeri, Malpensa 31,4, Bergamo 16,9 (unico in calo nei primi 10, -2,4%), totale 230,1 milioni (+5,0%); ENAC 229,7 milioni, coerente.
  - 15:00 **P25 pressa** "Prima indovina, poi guarda" (nero): uovo, lattina, panettone, pallina antistress, cellulare.
  - 18:30 **D44 ricavi dei club** (barre, carta, pubblico calcio): Deloitte Football Money League 2026, stagione 2024/25 (via Sky Sport 22/1/2026): Real Madrid 1.161 mln €, Inter 11ª 537,5, Milan 15° 410,4, Juventus 16ª 401,7.
  - 21:15 **D45 PS5 100 milioni** (hype, nero, pubblico gaming): Sony Business Data & Sales via Multiplayer.it 11/11/2026: PS5 oltre 100 milioni distribuite al 10/11/2026; PS4 117, PS3 87,4, PS2 160.
- Fonti lette in sessione: Multiplayer.it, Sky Sport, ENAC executive summary 2025, Italiavola (dati Assaeroporti), pagina Instagram del Reel Italia-Croazia.
- Calendario pieno fino al 13/12 (4 Reel al giorno). Prossimo rifornimento: dal 14/12.

## 08/12/2026 (controllo automatico del mattino)
- Post del 7/12 (lavoro da casa, pressa, Italia-Austria, speranza di vita) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- **Sfide**: Italia-Austria (7/12) ferma a 1 visualizzazione: quarta sfida di fila non distribuita (Bulgaria, Polonia, Croazia, Austria). Regola dei 4 Reel sotto la metà della mediana applicata: sfida fuori dal piano.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 128. Pressa 122 ieri (59,1% oltre 3 s, la tenuta migliore), lavoro da casa 119; freddo in casa salito a 150. Speranza di vita (7/12 sera) non ancora letta.
- Cambiato in base ai dati: **sostituite con Reel di dati le sfide del 9/12 (Irlanda) e del 10/12 (Lituania)** con `updateScheduledPost`; Slovacchia (oggi) resta come ultima verifica, Paesi Bassi (11/12) e Belgio (12/12) da sostituire domani se resta a 0. Cinema (tema migliore) la sera del 14/12; spiegone fuori fino al 15/12.
- Programmati (video dal commit 016d4e0):
  - 9/12 18:30 **D46 dolci di Natale** (barre, carta, pubblico cibo e prezzi), al posto di S12: Codacons via ANSA/SoldiOnline 5/12/2026, rincari 2021-2026: pandori e panettoni industriali +48,7%, torroni +56,4%, prodotti al cacao +57,3%, panettoni artigianali +25%, albero sintetico +24%; cacao in borsa +125%; sul 2025 circa +3%.
  - 10/12 18:30 **D47 stadi in Europa** (classifica3d, carta, pubblico calcio), al posto di S13: UEFA via Calcio e Finanza 25/9/2026, spettatori 2025/26: Inghilterra 48,4 mln, Germania 33,1, Spagna 23,7, Italia 23,1 (quarta), Francia 14,7; Inter terza in Europa per spettatori in casa (1.866.874).
  - 14/12 12:30 **D48 vacanze** (classifica3d, carta, pubblico viaggi): Eurostat EU-SILC 2025 via Eunews 30/7/2026 ed Euronews 10/8/2026: Italia 35,7% non può permettersi una settimana di vacanza (31,4% nel 2024), media UE 27,5%, Romania 61,4%, Lussemburgo 10,6%.
  - 14/12 15:00 **P26 pressa** "Natale sotto la pressa" (nero): pallina di Natale, budino, anguria, uovo, cellulare.
  - 14/12 18:30 **D49 inflazione di novembre** (asse, carta, pubblico soldi): stima flash Eurostat 1/12/2026 via Euronews: eurozona 3,7% (da 4,0%), Italia 5,6% invariata, Germania 2,7%, Francia 3,2%, Spagna 4,1%, Bulgaria 6,0%, Lituania 6,1% (solo i paesi citati).
  - 14/12 21:15 **D50 film più visti in Italia** (countdown, arancio, pubblico cinema): Cinetel al 23/11/2026 via Il Cineocchio 24/11: Odissea 59,0 mln €, Buen Camino 40,46 (solo 2026), Spider-Man: Brand New Day 38,6, Il diavolo veste Prada 2 32,22, Michael 25,84.
- Fonti lette in sessione: Il Cineocchio, Calcio e Finanza (2 articoli), La Nazione (Confcommercio, non usato), SoldiOnline (Codacons), Eunews, Euronews (vacanze e inflazione), QuiFinanza (Trovaprezzi, scartato: periodi di confronto non chiari), The Numbers (box office mondiale, non usato), LevelUp (GTA 6, stime non ufficiali: scartato), fuel-prices.eu (carburanti, dati per paese incompleti: scartato).
- Calendario pieno fino al 14/12 (4 Reel al giorno). Prossimo rifornimento: dal 15/12 (rientra lo spiegone).

## 09/12/2026 (controllo automatico del mattino)
- Post dell'8/12 (gioco dell'anno, pressa, Italia-Slovacchia, casa di proprietà) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- **Sfide**: Italia-Slovacchia (8/12) a 0, quinta di fila non distribuita. Sostituite con `updateScheduledPost` le ultime due sfide in calendario (11/12 Paesi Bassi, 12/12 Belgio): da oggi nessuna sfida programmata.
- **Anomalia**: D31 speranza di vita (7/12 21:15) ancora a 0 dopo 36 ore pur pubblicato: primo Reel non-sfida a 0, da ricontrollare domani.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 126,5. Pressa 122 (66,4% oltre 3 s), gioco dell'anno 130, casa di proprietà 124.
- Cambiato in base ai dati: sfide fuori fino al 19/12 (da ripensare prima del rientro); rientra lo spiegone il 15/12 come ultima prova su un tema di consumo del momento.
- Programmati (video dal commit e2f61bd):
  - 11/12 18:30 **D51 voli di Natale** (barre, carta, pubblico viaggi), al posto di S14: Assoutenti via Open 6/12/2026, tariffe più basse A/R 23/12-6/1: Ancona-Catania 561 €, Verona-Catania 482, Firenze-Palermo 457, Milano-Reggio C. 421, Milano-Palermo 305; treno Torino-Reggio 302 (Trenitalia).
  - 12/12 18:30 **D52 qualità della vita** (countdown, carta, pubblico città), al posto di S15: ItaliaOggi 2026 via GreenMe 16/11/2026: Bolzano 1000, Milano 949, Bologna 908 ... Verona 752 (10ª); Torino 26ª, Roma 30ª, Napoli 98ª, Taranto ultima (107ª).
  - 15/12 12:30 **D53 giochi Switch 2** (classifica3d, carta, pubblico gaming): Nintendo IR, Top Selling Title Sales Units al 30/9/2026: Mario Kart World 16,48 mln, Donkey Kong Bananza 5,05, Pokémon Z-A e Pokopia 4,04, Splatoon Raiders 2,42 ... Star Fox 1,17.
  - 15/12 15:00 **P27 pressa** "Chi arriva al boss finale?" (nero): lattina, budino, smartphone, pomodoro, cellulare.
  - 15/12 18:30 **D54 premi Champions** (barre, carta, pubblico calcio): stime Calcio e Finanza / Swiss Ramble 31/5/2026, Champions 2025/26: PSG 145,5 mln, Arsenal 142, Bayern 127,5 ... Inter 71,3 (13ª), Atalanta 70,4, Juventus 64,1 (17ª), Napoli 48,6 (23°).
  - 15/12 21:15 **SP06 spesa di Natale** (spiegone, arancio, pubblico soldi/consumi): Facile.it e Consumerismo, "Caro Natale" via SoldiOnline 1/12/2026: 17,8 miliardi (+8,4%), regali 9,2 mld (216 € a testa, +6%), viaggi 5 mld (27% parte, budget 673 €), tavola 3,2 mld (74 € a testa, +17%).
- Fonti lette in sessione: Open (Assoutenti), GreenMe (ItaliaOggi), Nintendo IR, Nintendo Everything (scartato per Splatoon: 2,24 contro 2,42 ufficiale), Calcio e Finanza, SoldiOnline, Rolling Stone (Spotify Wrapped Italia: senza numeri, non usato).
- Calendario pieno fino al 15/12 (4 Reel al giorno). Prossimo rifornimento: dal 16/12.

## 10/12/2026 (controllo automatico del mattino)
- Post del 9/12 (fecondità, pressa, dolci di Natale, social) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- **Anomalia**: D46 dolci di Natale (9/12 18:30, barre) a 3 visualizzazioni dopo 14 ore, gli altri del giorno 116-130. D31 speranza di vita (7/12) ancora a 0. Sette Reel non distribuiti in 6 giorni, sei alle 18:30. Utente avvisato con notifica.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 125,5. Pressa 130 (62,6% oltre 3 s), fecondità 125, social 116.
- Cambiato in base ai dati: 18:30 sotto osservazione (se D47 di stasera resta sotto 20, i dati delle 18:30 passano alle 18:00); pubblico nuovo sport (tennis) e università; corretto `countdown` che arrotondava sempre all'intero ignorando `dec`.
- Programmati (video dal commit bec3eb7):
  - 16/12 12:30 **D55 studenti stranieri** (asse, carta, pubblico giovani/università): Eurostat 2024 via Eunews 17/11/2026: Italia 5,3% degli iscritti (quartultima), media UE 8,7%, Lussemburgo 51,5%, Malta 35,6%, Cipro 21,6%, Austria 20,8%, Spagna 4,6%, Croazia 3,5%, Grecia 2,6%.
  - 16/12 15:00 **P28 pressa** "Chi dura di più?" (nero): pallina di Natale, smartphone, uovo, anguria, cellulare.
  - 16/12 18:30 **D56 salario minimo** (barre, carta, pubblico soldi e lavoro): Eurostat luglio 2026 via Euronews 4/8/2026, 20 paesi UE con dato: Lussemburgo 2.771 €, Irlanda 2.391, Germania 2.343 ... Spagna 1.425, Grecia 1.073 ... Bulgaria 620; senza salario minimo Italia, Austria, Danimarca, Finlandia, Svezia.
  - 16/12 21:15 **D57 premi tennis** (countdown, arancio, pubblico sport): classifica ATP prize money 2026 via OA Sport 1/12/2026: Zverev 17,9 mln $, Alcaraz 12,4, Sinner 11,5, Shelton 8,21 ... Cobolli 4,97 (7°), Djokovic 4,05 (10°).
- Fonti lette in sessione: Eunews (studenti), Euronews (salari minimi), OA Sport (tennis), Il Sole 24 Ore English (Spotify Wrapped: solo classifiche senza numeri, non usato), QuiFinanza (Circana USA: senza numeri, non usato), Infobuild (case riqualificate: dati incompleti, non usato), Box Office Mojo (copia ferma a febbraio, non usata).
- Calendario pieno fino al 16/12 (4 Reel al giorno). Prossimo rifornimento: dal 17/12.

## 11/12/2026 (controllo automatico del mattino)
- Post del 10/12 (espatri Spagna, pressa, stadi, Game Awards) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- **Anomalia delle 18:30 rientrata**: D47 stadi (10/12 18:30) a 117 e **D46 dolci di Natale risalito da 3 a 111**: era un ritardo di distribuzione. Niente spostamento alle 18:00. D38 Game Awards (10/12 21:15, hype) a 24 dopo 12 ore: da ricontrollare domani.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 124. Pressa 119 (55,2% oltre 3 s), stadi 117, espatri 113.
- Cambiato in base ai dati: 18:30 confermato; pubblico nuovo motori; spiegone in attesa del test SP06 (15/12); template `barre` con punto delle migliaia a 4 cifre (6.044) e campo `no_low`.
- Programmati (video dal commit c8e88f2):
  - 17/12 12:30 **D58 auto più vendute** (barre, carta, pubblico motori): UNRAE novembre 2026 via Fleet Magazine 3/12 e Motor1 2/12: Fiat Panda 6.044, Dacia Sandero 4.084, Jeep Avenger 3.886 ... VW T-Roc 2.355; mercato 130.661 (+5,2%).
  - 17/12 15:00 **P29 pressa** "Chi regge la pressione?" (nero): uovo, panettone, pallina, pomodoro, cellulare.
  - 17/12 18:30 **D59 disoccupazione giovanile** (asse, carta, pubblico giovani e lavoro): Eurostat ottobre 2026 via Orizzonte Scuola 2/12: Italia 21,8% (19,1% un anno fa), UE 15,9%, Finlandia 24,4, Francia 21,5, Grecia 14,7, Austria 13,2, Germania 7,6. UE ed eurozona confermati da biznis.rs.
  - 17/12 21:15 **D60 serie Netflix più viste** (countdown, arancio, pubblico TV): Netflix Tudum 16/7/2026, primo semestre 2026: His & Hers 104 mln, Bridgerton 100,2, I Will Find You 63,9, Stranger Things 55,6 ... The Night Agent 36,1.
- Fonti lette in sessione: Fleet Magazine, Motor1, Orizzonte Scuola, biznis.rs, Netflix Tudum, Affaritaliani (ascolti Sanremo, tenuto per gennaio), Money.it (livelli dei prezzi: scartato, numeri diversi da NSI Bulgaria), Pagella Politica (efficienza edifici: dati incompleti), ItaliaOggi (povertà: manca il dato italiano), Eunews (natalità: tema troppo vicino a D35).
- Calendario pieno fino al 17/12 (4 Reel al giorno). Prossimo rifornimento: dal 18/12.

## 12/12/2026 (controllo automatico del mattino)
- Post dell'11/12 (tredicesime, pressa, voli di Natale, intelligenza artificiale) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- D38 Game Awards risalito da 24 a 112: altro ritardo di distribuzione rientrato. Partenza lenta per D39 tredicesime (48) e D51 voli di Natale (22): da ricontrollare domani; i temi "spese di Natale" partono quasi sempre piano.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 123,5. Pressa 144 (61,4% oltre 3 s, la migliore del giorno), IA 129.
- Cambiato in base ai dati: niente Natale/spese il 18/12; cinema la sera (tema migliore) come seguito del Reel Marvel da 230; template `barre` ora mostra il `prefisso` ("+590%").
- Programmati (video dal commit ba842c0):
  - 18/12 12:30 **D61 effetto GTA VI in Italia** (barre, carta, pubblico gaming): NielsenIQ 1/12/2026, settimana di lancio 19-22/11 sulla settimana prima: GTA VI 17 mln € in 4 giorni (~75% dei giochi fisici), mercato 53 mln (+179%), giochi +590%, gamepad +139%, cuffie +130%, volanti +96%, PC gaming +74%, sedie +66%, console +64%, batterie +58%.
  - 18/12 15:00 **P30 pressa** "Quanti restano in piedi?" (nero): anguria, pallina, lattina, budino, cellulare.
  - 18/12 18:30 **D62 vita lavorativa** (asse, carta, pubblico soldi e lavoro): Eurostat 2025 via Eunews 16/7/2026: UE 37,5 anni, Italia 33 (penultima), Romania 32,7, Bulgaria 34,6, Germania 40,2, Danimarca 42,6, Svezia 43,4, Paesi Bassi 44; donne italiane 28,4, ultime in UE.
  - 18/12 21:15 **D63 film Marvel più visti** (classifica3d, arancio, pubblico cinema): The Numbers letto il 12/12/2026: Endgame 2,94 mld $, Brand New Day 2,53, Infinity War 2,05, No Way Home 1,92, Avengers 1,52 ... Civil War 1,15; Doomsday al cinema dal 16/12 (Napolike).
- Fonti lette in sessione: NielsenIQ, Eunews (vita lavorativa; PIL Q3 scartato, troppo pochi paesi), The Numbers, Napolike, La Nazione (box office 3-6/12, non usato), SoldiOnline (carburanti: prezzi con 3 decimali non adatti ad `asse`, tenuto da parte), Motor1 e Mimit (prezzi UE fermi ad aprile, scartati), Panorama e Il Giorno (incassi di sempre in Italia: lista senza Odissea, scartata), Fortune Italia (Supercoppa: articolo del 2025, scartato), Sisal (classifica giochi incompleta).
- Calendario pieno fino al 18/12 (4 Reel al giorno). Prossimo rifornimento: dal 19/12 (rientro possibile della sfida, ripensata).

## 13/12/2026 (controllo automatico del mattino)
- Post del 12/12 (prezzi delle case, pressa, qualità della vita, Avengers Doomsday) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Tredicesime (116) e voli di Natale (132) recuperati dopo la partenza lenta. D52 qualità della vita (12/12 18:30) a 0 dopo 16 ore: da ricontrollare domani.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 123. Pressa 121 (54,5% oltre 3 s), Avengers 123, prezzi delle case 88.
- Cambiato in base ai dati: il tema Natale/spese resta (i Reel lenti si riprendono); calcio la sera come nuovo test del `countdown` arancio; sfida ancora fuori (manca la grafica ripensata).
- Programmati (video dal commit 71ebcfd):
  - 19/12 12:30 **D64 premio della laurea** (asse, carta, pubblico soldi e studio): Censis 60° Rapporto 2026 via L'Espresso 4/12 e sintesi Censis: laureati 25-34 anni guadagnano +20,4% rispetto ai diplomati in Italia, Germania +29,1, Regno Unito +41,5, Francia +43,8, Spagna +47,9.
  - 19/12 15:00 **P31 pressa** "Scommetti prima del crack" (nero): smartphone, budino, panettone, pomodoro, cellulare.
  - 19/12 18:30 **D65 priorità dei giovani** (barre, carta, pubblico giovani): Censis 2026, 18-34 anni: famiglia 63,5%, equilibrio psichico 45, amore 35,9, lavoro 27,2 (quarto), autonomia 26,9, soldi 26,6 ... casa di proprietà 8,9, successo 3,7, potere 2,5.
  - 19/12 21:15 **D66 centravanti Serie A** (countdown, arancio, pubblico calcio): studio TuttoMercatoWeb 11/12/2026 dopo 14 giornate: Malen 13, Varela 12, Thuram 9, Pio Esposito 8, Raimondo 8 ... Pellegrino 6; Roma 15 gol dai centravanti.
- Fonti lette in sessione: L'Espresso e Quotidiano.net (Censis), sintesi Censis 2026 (Tecnica della Scuola), TuttoMercatoWeb, Forbes Italia (Spotify Wrapped: classifiche senza numeri, non usato), Il Foglio (gol italiani: pochi numeri, non usato), Multiplayer.it (smartphone: mancano 2022-2023, non usato), Eurosport (bloccato).
- Calendario pieno fino al 19/12 (4 Reel al giorno). Prossimo rifornimento: dal 20/12.

## 14/12/2026 (controllo automatico del mattino)
- Post del 13/12 (aeroporti, pressa, ricavi dei club, PS5) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- D52 qualità della vita (12/12 18:30) resta a 0 dopo 40 ore: non recuperato, come D31. Il resto del 13/12 tra 112 e 138 (PS5 il migliore).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 122,5. Pressa media 132 con la tenuta più alta.
- Cambiato in base ai dati: spiegone di nuovo alle 21:15 (serve almeno 3 a settimana); gaming alle 18:30 al posto della sfida, che resta fuori.
- Programmati (video dal commit 08fcbf1):
  - 20/12 12:30 **D67 rincari del cibo di Natale** (barre, carta, pubblico cibo e prezzi): Adusbef su dati Istat via ANSA/Soldionline 5/12/2026, su un anno: ortaggi freschi +33,9%, legumi verdi +10, tuberi +9,6, insalate +9,5, frutta +6,5, uova +6,2, acqua +4,3, carne +3,9, pesce +3,6; pranzo di Natale circa 100 milioni in più a parità di consumi.
  - 20/12 15:00 **P32 pressa** "Conta quanti si rompono" (nero): panettone, pallina, lattina, anguria, cellulare.
  - 20/12 18:30 **D68 record ai Game Awards** (barre, carta, pubblico gaming): Clair Obscur 9 (2025), GTA VI 8 su 9 candidature (2026, 10 in tutto con i Most Anticipated), The Last of Us Part II 7 (2020), Baldur's Gate 3 6 (2023). Fonti: Wccftech, PC Gamer, OpenCritic.
  - 20/12 21:15 **SP07 aumenti Netflix** (spiegone, arancio, pubblico TV/streaming): Selectra 30/11/2026: pubblicità 6,99→7,99, Standard 13,99→14,99, Premium 19,99→21,99 (263,88 €/anno, +24), utente extra +1 €.
- Fonti lette in sessione: Open (Big di Sanremo 2027: 25 nomi, nessun numero utile, tenuto per gennaio), Soldionline (Adusbef; città più care Codacons di settembre, valori approssimativi, non usato), QuiFinanza (OnePlaceSubs abbonamenti, tenuto da parte; città più care), Istat prezzi provvisori novembre (energetici +62,7%, aspettare i definitivi del 16/12), Selectra, Wccftech, PC Gamer, OpenCritic. La Sicilia (saldi) non raggiungibile.
- Calendario pieno fino al 20/12 (4 Reel al giorno). Prossimo rifornimento: dal 21/12.

## 15/12/2026 (controllo automatico del mattino)
- Post del 14/12 (vacanze, pressa, inflazione, film più visti in Italia) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- D49 inflazione (14/12 18:30) a 32 dopo 16 ore: da ricontrollare domani. P26 pressa con la tenuta migliore del mese (70,4% oltre 3 s, 10,6 s di visione).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 122. Pressa media 130; vacanze 122, film 103.
- Cambiato in base ai dati: nessuna soglia superata; sfida ancora fuori, calcio alle 18:30 legato a una partita del giorno dopo; spiegone viaggi la sera (il tema viaggi tiene).
- Programmati (video dal commit 7dc81ab):
  - 21/12 12:30 **D69 Una poltrona per due** (asse, carta, pubblico TV): Auditel via TV Sorrisi e Canzoni e Centro Meteo Italiano, spettatori il 24/12: 2020 2,933 mln (12,7%), 2021 2,459 (14,6%), 2022 1,948 (14,2%), 2023 2,092 (15,4%), 2024 2,408 (17,17%), 2025 2,086 (15,4%).
  - 21/12 15:00 **P33 pressa** "Fai il tuo pronostico" (nero): panettone, uovo, pallina dell'albero, lattina, cellulare.
  - 21/12 18:30 **D70 Supercoppa** (barre, carta, pubblico calcio): Sky Sport 22/12/2025: Juventus 9, Inter 8, Milan 8, Lazio 5, Napoli 3, Roma 2, Sampdoria, Parma, Fiorentina 1 (38 edizioni); Inter-Lazio a San Siro il 22/12/2026 ore 21 (Calcio e Finanza, 39ª edizione).
  - 21/12 21:15 **SP08 skipass** (spiegone, arancio, pubblico viaggi/montagna): Altroconsumo 18/11/2026, 40 località: giornaliero più caro 89 € (Dolomiti Superski, Madonna di Campiglio, Adamello-Brenta), più economico Champorcher 36 €, medio 70 € (52 nel 2021/22, +6% sull'anno), Zermatt-Cervinia 124,51 €, 5 giorni 313 € (236 nel 2021/22).
- Fonti lette in sessione: Il Sole 24 Ore e Rolling Stone (Spotify Wrapped 2026: classifiche senza numeri, non usato), Calcio e Finanza, Sky Sport, Altroconsumo, Sky TG24 (skipass, Assoutenti), QuiFinanza (sigarette 2027: manovra non ancora approvata, tenuto da parte), Eunews (sprechi alimentari senza dati per paese; caregiver, tenuto da parte; passeggeri marittimi, solo 3 paesi), TV Sorrisi e Canzoni, Centro Meteo Italiano. La Sicilia non raggiungibile.
- Calendario pieno fino al 21/12 (4 Reel al giorno). Prossimo rifornimento: dal 22/12 (servono altri 2 spiegoni nella settimana 21-27/12).

## 16/12/2026 (controllo automatico del mattino)
- Post del 15/12 (giochi Switch 2, pressa, premi Champions, spese di Natale) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- D49 inflazione recuperato a 107 (era 32). D53 Switch 2 fermo a 64 (15,8% oltre 3 s); SP06 spese di Natale a 8 dopo 12 ore.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 121. Pressa media 127.
- Cambiato in base ai dati: spiegone sotto osservazione; se domani SP06 resta sotto 60 lo spiegone esce per una settimana e SP07, SP08 e SP09 vanno sostituiti con Reel di dati. SP09 messo su un tema non natalizio (tecnologia). Soldi e lavoro sul template `asse` (il più stabile); sfida ancora fuori.
- Programmati (video dal commit 7127626):
  - 22/12 12:30 **D71 caregiver in UE** (classifica3d, carta, pubblico famiglia): Eurostat 2025, rilascio 11/12/2026 via Orizzonte Scuola e Brussels Times, 18-74 anni che si occupano di figli, nipoti o parenti fragili: Italia 28,2% (penultima), Romania 20,9, Lituania 28,4, Malta 30,4, Grecia 32, Spagna 33,5, media UE 35,6, Francia 38,4, Germania 40,2, Cipro 42,9, Paesi Bassi 43,6, Svezia 50,2.
  - 22/12 15:00 **P34 pressa** "Chi cede per primo?" (nero): lattina, pallina dell'albero, pomodoro, budino, cellulare.
  - 22/12 18:30 **D72 stipendi in UE 2025** (asse, carta, pubblico soldi e lavoro): Eurostat via QuiFinanza 12/11/2026, lordo annuo a tempo pieno: Italia 34.213 €, media UE 41.464, Malta 35.003, Spagna 35.125, Slovenia 37.586, Germania 56.360, Lussemburgo 85.609, Bulgaria 16.201 (Paesi Bassi non disponibili).
  - 22/12 21:15 **SP09 telefoni più cari per l'AI** (spiegone, arancio, pubblico tecnologia): IDC via SmartWorld 4/12/2026 e Notebookcheck 3/12/2026: circa metà di DRAM e NAND bloccata dagli accordi AI, prezzo medio smartphone +16,5% nel 2027 (fino a +30% per alcuni marchi), spedizioni 2026 -14% (circa 1 miliardo contro 1,27), PC +15,7% nel 2027, sollievo non prima della seconda metà del 2028.
- Fonti lette in sessione: Orizzonte Scuola e Brussels Times (caregiver), QuiFinanza (stipendi), SmartWorld e Notebookcheck (IDC), Money.it (sigarette: date degli aumenti 2027 incerte, non usato), Il Giorno (Lotteria Italia: solo dati dell'edizione scorsa, non usato), PureXbox (migliori giochi 2026 su Metacritic: lista di novembre con remaster, non usato).
- Calendario pieno fino al 22/12 (4 Reel al giorno). Prossimo rifornimento: dal 23/12.

## 17/12/2026 (controllo automatico del mattino)
- Post del 16/12 (studenti stranieri, pressa, salario minimo, tennis) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 121. Migliore del 16/12: P28 pressa 154 (68,2% oltre 3 s). SP06 spese di Natale fermo a 39; D56 salario minimo 76.
- **Cambiato in base ai dati: spiegone fuori per una settimana** (4 uscite di fila sotto la metà della mediana). Sostituiti in Metricool (stessi slot, `updateScheduledPost`, video dal commit 2ea3ad9):
  - 20/12 21:15 SP07 → **D73 prezzi Netflix** (asse con decimali, arancio, pubblico TV): Selectra 30/11/2026, pubblicità 6,99→7,99, Standard 13,99→14,99, Premium 19,99→21,99; Spagna Premium 21,99 (Money.it 23/9/2026).
  - 21/12 21:15 SP08 → **D74 Avengers: Doomsday primo giorno** (classifica3d, arancio, pubblico cinema): Cinetel via BoxOfficeBiz e Quarta Parete 17/12/2026, 4.184.279 € e 473.631 spettatori il 16/12; Spider-Man: Brand New Day 4.151.954; Dune Parte Tre 411.439; Cinefacts 2/1/2020: Endgame 5.377.882, Tolo Tolo 8.668.926, Il Re Leone 3.137.388.
  - 22/12 21:15 SP09 → **D75 skipass per località** (barre, arancio, pubblico montagna): Altroconsumo 18/11/2026, giornaliero alta stagione: Dolomiti Superski e Madonna di Campiglio 89, Cortina 84, Alta Badia e Val Gardena 83, Courmayeur 75, Bormio 65, Via Lattea e Pila 60, Bardonecchia 52, Limone 48, Champorcher 36; media 68,86.
- Programmati il 23/12 (video dal commit 2ea3ad9):
  - 12:30 **D76 viaggi di Natale** (punti, carta, pubblico viaggi): Facile.it/EMG 3/12/2026, 10,8 milioni in viaggio, 57% in auto (487 km), 2,2 milioni in aereo, 84% in Italia, 674 € a testa; Istat 1/1/2026 via Tuttitalia: Lombardia 10.065.694.
  - 15:00 **P35 pressa** "Chi arriva a Natale?" (nero): pallina dell'albero, pomodoro, panettone, anguria, cellulare.
  - 18:30 **D77 spettatori Serie A** (barre, carta, pubblico calcio): Calcio e Finanza via Sky Sport 8/12/2026, dopo 14 giornate: Inter 75.308, Milan 74.506, Roma 65.796 … Lazio 14ª 16.524, Venezia 10.836.
  - 21:15 **D78 prezzo record degli smartphone** (asse, arancio, pubblico tecnologia): Omdia via SmartWorld 11/12/2026, prezzo medio 596 $ nel 2026 (+27,5%), 636 $ nel 2027; Android 374→397, iPhone 1.238→1.260; 982,5 milioni di spedizioni nel 2027.
- Template `asse`: nuovo campo `dec` per i decimali.
- Fonti lette senza esito: Altroconsumo panettoni (solo fasce di prezzo), Infodata povertà percepita (tabella incompleta), soldionline Caro Natale (troppo vicino a SP06), Istat indicatori demografici (senza regioni). Il Sole 24 Ore e Eurostat non raggiungibili.
- Calendario pieno fino al 23/12 (4 Reel al giorno). Prossimo rifornimento: dal 24/12 (Vigilia: niente spiegone fino al 23/12, poi al massimo uno nella settimana).

## 18/12/2026 (controllo automatico del mattino)
- Post del 17/12 (auto di novembre, pressa, disoccupazione giovani, serie Netflix) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- D60 serie Netflix (17/12 21:15, countdown) pubblicato con link attivo ma a 0 visualizzazioni dopo 13 ore: da ricontrollare domani (secondo countdown a 0 dopo D52).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 120,5. Migliore del 17/12: P29 pressa 137 (61,6% oltre 3 s). D56 salario minimo risalito a 129.
- Cambiato in base ai dati: nessuna soglia superata; spiegone ancora fuori (finestra fino al 24/12 compreso), al suo posto cinema alle 21:15; countdown sospeso finché non si chiarisce D60.
- Programmati il 24/12 (video dal commit 2acaaad):
  - 12:30 **D79 prezzo del panettone** (asse, carta, pubblico cibo): Linkiesta 5/12/2026, media di 13 pasticcerie di Milano 46,62 €/kg (+4,1%), da 42 a 52; supermercato media 8,88 €/kg, da 4,27 a 16,99.
  - 15:00 **P36 pressa** "Vigilia sotto la pressa" (nero): budino, panettone, smartphone, pallina dell'albero, cellulare.
  - 18:30 **D80 spese impreviste in UE** (classifica3d, carta, pubblico soldi): Eurostat 2025 via Eunews 11/11/2026: Paesi Bassi 15,3%, Rep. Ceca e Malta 18,7, Italia 25,6, media UE 29,2, Bulgaria 42,4, Lettonia 43,7, Grecia 50,5.
  - 21:15 **D81 film più visti dal 1996** (barre, arancio, pubblico cinema): SIAE via Box Office Benful e AGI 26/1/2026: Titanic 13,88 mln, Quo vado? 9,96, La vita è bella 9,70, Buen Camino 9,14 (al 25/1), Sole a catinelle 8,65, Il ciclone 7,96, Avatar 7,94, Fuochi d'artificio 7,51, Tolo Tolo 7,06, Chiedimi se sono felice 6,86.
- Fonti lette senza esito: SmartWorld e Le Grand Continent (Spotify Natale: niente numeri di stream), Sky Sport e 90min (campione d'inverno: statistiche di gennaio, numeri che non tornano), Stat Sniper (classifica Serie A parziale, fonte debole), QuiFinanza (regali: solo variazioni di ricerche). Kworb e Wikipedia non raggiungibili.
- Calendario pieno fino al 24/12 (4 Reel al giorno). Prossimo rifornimento: dal 25/12 (Natale; spiegone di nuovo possibile, al massimo uno nella settimana, su cinema o gaming).

## 19/12/2026 (controllo automatico del mattino)
- Post del 18/12 (GTA VI in Italia, pressa, vita lavorativa UE, film Marvel) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- D60 serie Netflix (countdown, 17/12) ancora a 0 dopo 36 ore: countdown sospeso (2 uscite a 0 su 4).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 120,5. Migliore del 18/12: P30 pressa 137 (52,1% oltre 3 s, primo commento). D63 film Marvel 105 (18,6% oltre 3 s).
- Cambiato in base ai dati: nessuna soglia superata. Spiegone ancora fuori anche a Natale (al suo posto `hype`, la tenuta migliore fra i Reel di dati); classifica3d sotto osservazione (se D80 e D83 restano sotto il 25% oltre 3 s, si accorcia o si passa ad `asse`).
- Programmati il 25/12 (video dal commit c860bd4):
  - 12:30 **D82 prezzi a novembre** (barre, carta, pubblico soldi/bollette): Istat, prezzi al consumo novembre 2026 definitivi, 16/12/2026: energia regolata +62,8%, mercato libero +30,6, beni +7,7, indice generale NIC +5,4, servizi di trasporto +2,8, servizi +2,5, tempo libero e cura +2,4, carrello +2,2, inflazione di fondo +1,7, comunicazioni +0,6.
  - 15:00 **P37 pressa** "Natale: chi resiste?" (nero): smartphone, pallina antistress, panettone, lattina, cellulare.
  - 18:30 **D83 AI generativa in UE** (classifica3d, carta, pubblico tecnologia): Eurostat 17/12/2026 via Brussels Times, To Vima, Corriere Università: Italia 31,2% (ultima; 19,9% nel 2025), Polonia 39,8, Romania 40,1, Germania 41,9, media UE 47,9, Grecia 54, Cipro 65, Finlandia 65,1, Danimarca 67,7.
  - 21:15 **D84 All I Want for Christmas** (hype, nero, pubblico musica): Viberate (dati Spotify) via Stacker 15/12/2026: 213,8 mln di stream a dicembre 2025, circa 56 mln nella settimana 18-24/12/2025, 118,9 mln dal 1/11 al 6/12/2026, circa 342 mln in 12 mesi (87% tra novembre e dicembre), totale oltre 2,66 mld.
- Fonti lette senza esito: Brussels Times giocattoli (Eurostat 2024, nessun dato italiano), Euronews cioccolato (Italia senza valore), Fortune Italia e ANSA Coldiretti (pranzo 2019 / viaggi, già coperti da D76), Codacons via NewSicilia (solo totali), Teleborsa regali e ReportAziende (pochi dati confrontabili). Capitalist ed eventi.news non raggiungibili.
- Calendario pieno fino al 25/12 (4 Reel al giorno). Prossimo rifornimento: dal 26/12.

## 20/12/2026 (controllo automatico del mattino)
- Post del 19/12 (laurea e stipendio, pressa, priorità dei giovani, bomber Serie A) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 120,5. Migliore del 19/12: D65 priorità dei giovani 134 (43% oltre 3 s); P31 pressa 121 con la tenuta più alta (61,9%). D64 laurea 108, solo 20% oltre 3 s.
- Cambiato in base ai dati: nessuna soglia superata, piano invariato. Countdown di nuovo utilizzabile (D66 regolare a 114 dopo le due uscite a 0); spiegone ancora fuori.
- Programmati il 26/12 (video dal commit 0d57189):
  - 12:30 **D85 chi sbaglia il regalo** (barre, carta, pubblico consumi): Ipsos Doxa per eBay, dicembre 2025, via Teleborsa e TechPrincess 18/12/2025: amici 24%, partner 21%, mamme e fratelli 17%, zii 12%, colleghi 9%, cugini 7%; 44% ha ricevuto almeno un regalo non gradito.
  - 15:00 **P38 pressa** "Santo Stefano: chi si salva?" (nero): uovo, pallina dell'albero, anguria, pallina antistress, cellulare.
  - 18:30 **D86 nati nel 2025** (punti, carta, pubblico famiglia e società): Istat, bilancio demografico 2025, 17/12/2026, via L'Adige e Sbircialanotizia: 355.772 nati (-3,8%), 49.002 da genitori stranieri, 31.440 da coppie miste, 1,14 figli per donna; decessi 653.950, iscrizioni dall'estero 463.178, cancellazioni 159.955.
  - 21:15 **D87 spesa per l'istruzione in UE** (asse, arancio, pubblico scuola e lavoro): Eurostat 2024 elaborato da Openpolis e Con i Bambini, via News Istruzione 15/12/2026: Irlanda 2,7% del Pil, Grecia 3,9, Romania e Italia 4,0, media UE 4,9, Estonia e Belgio 6,3, Svezia 7,2.
- Fonti lette senza esito: Forbes Spotify Wrapped Italia (solo posizioni, nessun numero), Circana via QuiFinanza (classifica USA senza importi), Alinea via Multiplayer e Instant Gaming (stime Steam incoerenti tra loro), Istat e Idealista nomi dei neonati (solo top 5 senza numeri), Sanremo ascolti (cifre diverse tra le fonti), Confcommercio saldi 2027 (pagina con date incoerenti). Money.it non raggiungibile.
- Calendario pieno fino al 26/12 (4 Reel al giorno). Prossimo rifornimento: dal 27/12.

## 21/12/2026 (controllo automatico del mattino)
- Post del 20/12 (ortaggi e pranzo di Natale, pressa, record Game Awards, prezzi Netflix) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 119,5. Migliore del 20/12: P32 pressa 128 (55,5% oltre 3 s, 8,6 s). D67 ortaggi 98 e D68 Game Awards 109, entrambe sotto i 3 s di tempo medio. D73 Netflix a 0 dopo 13 ore (lettura presto, da ricontrollare).
- Cambiato in base ai dati: nessuna soglia superata, piano invariato. Barre solo corte; alle 21:15 un `hype` (la tenuta migliore fra i Reel di dati). Corretto il `countdown`: punto delle migliaia anche sui numeri a 4 cifre.
- Programmati il 27/12 (video dal commit 8d93712):
  - 12:30 **D88 spumante delle feste** (barre, carta, pubblico cibo e bevande): UIV, Osservatorio del vino, 18/12/2026, via Wine Meridian e Tasting Life: 373 mln di bottiglie stappate nel mondo tra Vigilia e Capodanno (+4,2%, quasi 500 al secondo); produzione 2025 Prosecco oltre 705 mln, Asti 53,8, Franciacorta 20,3, Trento 13,3.
  - 15:00 **P39 pressa** "Ultima domenica: chi resiste?" (nero): lattina, uovo, budino, pallina dell'albero, cellulare.
  - 18:30 **D89 ranking ATP di fine 2026** (countdown, carta, pubblico sport/tennis): ATP al 14/12/2026 via OA Sport: Zverev 10.350, Sinner 7.950, Alcaraz 7.600, Shelton 5.570, Medvedev 4.220, Fils 3.825, Cobolli 3.680, Tiafoe 3.590, Fritz 3.300, Jodar 3.234; Darderi 21°, Musetti 27°.
  - 21:15 **D90 Doomsday debutto mondiale** (hype, nero, pubblico cinema): Deadline (19/12) e TheWrap (20/12), stime: 975 mln $ nel mondo al primo weekend, secondo di sempre; record Endgame 1,22 mld $, Spider-Man: Brand New Day 932 mln $, Il risveglio della Forza 529 mln $; Nord America circa 365 mln $.
- Fonti lette senza esito: Agimeg e Il Giorno (Lotteria Italia: solo 4 regioni con numeri, edizione precedente), Dellevittorie (Housing in Europe: troppi dati mancanti), Il Mondo del Lavoro (ferie in UE: fonti deboli e incomplete), SpazioGames e Tuttotek (Steam: già coperto da D34), Okviaggi (Capodanno: prezzi non confrontabili), Istat Statreport ICT (solo imprese). Variety non raggiungibile.
- Calendario pieno fino al 27/12 (4 Reel al giorno). Prossimo rifornimento: dal 28/12.

## 22/12/2026 (controllo automatico del mattino)
- Post del 21/12 (Una poltrona per due, pressa, Supercoppa, Doomsday primo giorno in Italia) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D73 Netflix (20/12) risulta pubblicato ma ancora a 0 nelle statistiche: lettura mancante, non un errore.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 119,5. Migliore del 21/12: P33 pressa 135 (67,8% oltre 3 s, 10,4 s). D69 Una poltrona per due 112 con 48,5%; D74 Doomsday Italia 116 ma solo 24% (classifica 3D).
- Cambiato in base ai dati: nessuna soglia superata, piano invariato. Niente classifica 3D e niente Doomsday il 28/12; pressa con apertura che si rompe; gancio a sorpresa (Como secondo) nel Reel delle 21:15.
- Programmati il 28/12 (video dal commit cc0bcc5):
  - 12:30 **D91 durata dei saldi** (barre, carta, pubblico consumi): calendari regionali saldi invernali 2027 via Money.it (30/11/2026) e DiLei (17/12/2026), giorni dal 5 gennaio: Friuli V. G. 86 (fino al 31/3), Sicilia 70, Lazio 56, Veneto 55, Liguria 45, Alto Adige 29 (fino al 2/2 nella maggior parte dei comuni).
  - 15:00 **P40 pressa** "Lunedì: chi cede prima?" (nero): pomodoro, lattina, pallina antistress, smartphone, cellulare.
  - 18:30 **D92 posti di lavoro vacanti** (asse, carta, pubblico lavoro): Eurostat, 3° trimestre 2026, comunicato del 16/12/2026, via Orizzonte Scuola (19/12) e Cyprus Mail (16/12): Paesi Bassi 4,0%, Austria 2,8, Germania 2,3, Francia 2,2, media UE 1,9, Italia 1,4 (provvisorio), Spagna 0,9, Romania 0,5.
  - 21:15 **D93 Serie A nell'anno solare 2026** (countdown, arancio, pubblico calcio): Tuttomercatoweb 20/12/2026, punti nelle partite giocate nel 2026: Inter 88, Como 77, Roma 73, Lazio 72, Milan 70, Juventus 64, Napoli 63, Atalanta 60, Bologna 55, Fiorentina 45.
- Fonti lette senza esito: Brussels Times costi della casa (Italia assente), Tom's Hardware Steam (articolo del 2021), Teleborsa/Facile.it e ItaliaOggi viaggi di Natale (già coperti dal 23/12). Lotteria Italia scartata (tema di gioco d'azzardo).
- Calendario pieno fino al 28/12 (4 Reel al giorno). Prossimo rifornimento: dal 29/12.

## 23/12/2026 (controllo automatico del mattino)
- Post del 22/12 (caregiver in UE, pressa, stipendi in UE, skipass) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D73 Netflix (20/12) ancora a 0 nelle statistiche ma pubblicato: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 119. Migliore del 22/12: D72 stipendi UE 131 (asse); P34 pressa 118 con la tenuta più alta (68,2% oltre 3 s, 8,1 s).
- Cambiato in base ai dati: nessuna soglia superata, piano invariato (spiegone e sfida ancora fuori). Casa e giovani resta il tema dati più stabile: torna alle 12:30. Corretto il template `asse`: tacche della scala con la virgola decimale.
- Programmati il 29/12 (video dal commit cc5f64e):
  - 12:30 **D94 quanta casa con 200 mila euro** (barre, carta, pubblico casa): elaborazione su Idealista, prezzi case usate 3° trimestre 2026 (2/10/2026): Milano 5.659 €/m² → 35 m², Firenze 4.800 → 42, Roma 3.810 → 52, media Italia 2.031 → 98, Reggio Calabria 778 → 257, Caltanissetta 639 → 313.
  - 15:00 **P41 pressa** "Martedì: chi arriva in fondo?" (nero): smartphone, budino, anguria, pallina antistress, cellulare.
  - 18:30 **D95 film più visti della stagione** (punti, carta, pubblico cinema): Cinetel 1/11/2025-31/10/2026 via QN 1/12/2026 (Biglietto d'oro Anec): Buen Camino 9.567.442, Odissea 7.021.819, Spider-Man: Brand New Day 4.804.979, Oi vita mia 1.202.513, La grazia 1.056.399.
  - 21:15 **D96 novembre sopra 2 gradi** (asse, arancio, pubblico ambiente): Copernicus 9/12/2026: novembre 2026 +2,05 °C sul 1850-1900, 12 giorni di fila sopra 2 °C (19-30/11); Copernicus 14/1/2026: 2024 +1,60, 2025 +1,47, 2023 circa +1,48.
- Fonti lette senza esito: Sky TG24/Altroconsumo e Fanpage/Coldiretti sul cenone di Capodanno (dati del 2025 o senza confronti), Missionline aeroporti (nessuna classifica completa), Euronews Spotify Wrapped (solo Bad Bunny con un numero). Hype scartato per il clima: il template accetta solo soldi e persone.
- Calendario pieno fino al 29/12 (4 Reel al giorno). Prossimo rifornimento: dal 30/12.

## 24/12/2026 (controllo automatico del mattino)
- Post del 23/12 (viaggi di Natale, pressa, spettatori Serie A, smartphone) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D73 Netflix (20/12) ancora a 0 nelle statistiche ma pubblicato: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 118,5. Migliore del 23/12: P35 pressa 124 (64,1% oltre 3 s, 7,6 s). D76 viaggi di Natale (37) e D78 smartphone (29) molto sotto la mediana.
- Cambiato in base ai dati: nessuna soglia superata, piano invariato (spiegone e sfida ancora fuori). Dopo i due Reel deboli su spese delle feste e prezzi, il 30/12 punta su persone e sport con l'Italia al centro. Kicker dell'`hype` accorciato perché su due righe toccava il titolo.
- Programmati il 30/12 (video dal commit ee5dba1):
  - 12:30 **D97 matrimoni in UE** (asse, carta, pubblico famiglia): Istat, Matrimoni anno 2025 (17/12/2026): nuzialità 2024 Italia 2,9 per mille (la più bassa in UE), Portogallo 3,4, Grecia 3,5, Spagna 3,6, media UE 3,9; 2025: 165.542 matrimoni (-4,5%), tasso 2,8, rito civile 64%.
  - 15:00 **P42 pressa** "Fine anno: chi regge?" (nero): panettone, uovo, pomodoro, budino, cellulare.
  - 18:30 **D98 Formula 1 2026** (countdown, carta, pubblico motori): classifica finale piloti dopo Abu Dhabi (6/12/2026) via Sky Sport, OA Sport e Motorsport.com, ricorso McLaren respinto il 12/12: Antonelli 442, Verstappen 341, Russell 294, Norris 284, Hamilton 283, Leclerc 262, Piastri 200, Hadjar 130, Lawson 91 (92 per Sky, 91 per le altre due), Gasly 54; Mercedes 734 nei costruttori.
  - 21:15 **D99 Switch 2 console vendute** (hype, nero, pubblico gaming): Nintendo IR, Dedicated Video Game Sales Units al 30/9/2026: Switch 2 26,35 mln, GameCube 21,74, Nintendo 64 32,93, Switch 157,20.
- Fonti lette senza esito: Rolling Stone e Forbes su Spotify Wrapped 2026 (classifiche senza numeri), Money.it e Informazione Fiscale sulle pensioni 2027 (importi legati alla manovra ancora in discussione), Trend-online sui prezzi 2027 (nessun aumento con numeri), Multiplayer.it ricavi Steam (stima di luglio), Eunews inflazione UE di novembre (troppo vicina a D82).
- Calendario pieno fino al 30/12 (4 Reel al giorno). Prossimo rifornimento: dal 31/12.

## 25/12/2026 (controllo automatico del mattino)
- Post del 24/12 (panettone, pressa, spese impreviste, film più visti) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D81 film più visti (24/12) e D73 Netflix (20/12) a 0 nelle statistiche ma pubblicati: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 118,5. Migliore del 24/12: D80 spese impreviste in UE 133 (classifica3d, 41% oltre 3 s); P36 pressa 121 con la tenuta più alta (63,6%, 9,5 s).
- Cambiato in base ai dati: nessuna soglia superata, piano invariato (spiegone e sfida ancora fuori). classifica3d di nuovo utilizzabile per classifiche di paesi. Il 31/12 tutto legato al Capodanno e alla fine dell'anno. Copertina dell'hype TV con etichetta corta ("TV") perché "Capodanno in TV" toccava l'emoji.
- Programmati il 31/12 (video dal commit 3f873f9):
  - 12:30 **D100 chi entra prima nel 2027** (barre, carta, pubblico viaggi/curiosità): Timeanddate, ore di anticipo sull'Italia: Kiritimati 13, Auckland 12, Sydney 10, Tokyo 8, Pechino 7, Dubai 3, Mosca 2, Atene 1; New York 6 ore dopo.
  - 15:00 **P43 pressa** "Ultimo giorno: chi arriva al 2027?" (nero): lattina, pallina antistress, smartphone, pallina dell'albero, cellulare.
  - 18:30 **D101 bomber dell'anno solare 2026** (countdown, carta, pubblico calcio): Sky Sport 23/12/2026: Malen 28, Thuram 19, Krstovic 19, Douvikas 17, Lautaro 15, Pio Esposito 15, Varela 13, McTominay 13, Pellegrino 12, Rabiot 11 (Nico Paz anche a 11); Raphinha 30 nei 5 grandi campionati.
  - 21:15 **D102 Capodanno in TV** (hype, nero, pubblico TV): Auditel via Sorrisi, Libero e Il Fatto Quotidiano: L'anno che verrà 2025 5.204.000 (35,5%), Capodanno in musica 2025 3.601.000 (28,2%), Rai 1 2021 6.453.000, Rai 1 2020 8.152.000 (prima parte).
- Fonti lette senza esito: Brussels Times e Cyprus Mail sui consumi pro capite Eurostat 2025 (Italia assente), Tecnica della Scuola sui NEET (solo Italia e media UE), Il Sussidiario, Open e Affaritaliani sugli ascolti del Capodanno 2023 (nessun numero).
- Calendario pieno fino al 31/12 (4 Reel al giorno). Prossimo rifornimento: dal 1/1/2027.

## 26/12/2026 (controllo automatico del mattino)
- Post del 25/12 (prezzi a novembre, pressa, AI generativa, Mariah Carey) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D81 (24/12) e D73 (20/12) ancora a 0 nelle statistiche ma pubblicati: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 117,5. Migliore del 25/12: D84 All I Want for Christmas 121 (hype); P37 pressa 115 con la tenuta più alta (60,7%, 8,7 s). D82 prezzi a novembre fermo a 46.
- Cambiato in base ai dati: prezzi e rincari fuori dal piano fino al 2/1 (SP06, D78, D82 tutti sotto la metà della mediana). Spiegone e sfida ancora fuori. Gancio di D104 riscritto (andava su tre righe) e kicker di D105 accorciato (toccava il titolo).
- Programmati l'1/1/2027 (video dal commit 9836169):
  - 12:30 **D103 età mediana in UE** (asse, carta, pubblico società): Eurostat al 1/1/2025 via BTA, To Vima ed Eunews: Italia 49,1 (la più alta, +3,9 dal 2015), Bulgaria e Portogallo 47,3, Grecia 47,2, media UE 44,9, Malta 40,0, Lussemburgo 39,8, Irlanda 39,6.
  - 15:00 **P44 pressa** "Primo dell'anno: chi parte bene?" (nero): budino, anguria, pallina antistress, uovo, cellulare.
  - 18:30 **D104 buoni propositi** (barre, carta, pubblico stile di vita): YouGov Italia 5/2/2026 (1.051 interviste, 27-28/1/2026): 87% fa propositi, leggere 40%, aria aperta 32, yoga/meditazione 22, palestra 19, corso online 18, attività creative 17, sport 16; sempre mantenuti 7%; mancanza di tempo 39%.
  - 21:15 **D105 Capodanno a Rio** (hype, nero, pubblico viaggi ed eventi): stime del Comune di Rio via Agência Brasil e Diário do Rio (2/1/2026): Copacabana 2,6 mln (2,5 l'anno prima), tutta Rio 5,1 mln su 13 palchi; Istat al 1/1/2026: Milano 1.362.863, Roma 2.745.062.
- Fonti lette senza esito: Eurostat Statistics Explained (sito fermo per manutenzione fino al 4/1), La Sicilia (non raggiungibile), Quotidiano Sanità e Brussels Times (solo Italia, Irlanda e UE).
- Calendario pieno fino all'1/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 2/1/2027.

## 27/12/2026 (controllo automatico del mattino)
- Post del 26/12 (regali sbagliati, pressa, nati nel 2025, spesa per l'istruzione) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D81 (24/12), D73 (20/12) e il Netflix del 17/12 ancora a 0 nelle statistiche ma pubblicati: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 118. Migliore del 26/12: D86 nati nel 2025 124 (punti, 5,5 s di tempo medio); P38 pressa 120 con la tenuta più alta (63,7%, 7,7 s). D82 prezzi a novembre risalito a 72.
- Cambiato in base ai dati: nessuna soglia superata, piano invariato (spiegone e sfida ancora fuori, prezzi fuori fino al 2/1). Ponti con 3 frasi invece di 4 (una restava a schermo meno di un secondo); ganci di ponti, pressa e Sanremo accorciati (andavano su tre righe, quello della pressa toccava la pressa); copertina dei ponti con l'ombrellone (il calendario emoji mostrava "17 luglio").
- Programmati il 2/1/2027 (video dal commit 4a65bee):
  - 12:30 **D106 ponti 2027** (barre, carta, pubblico lavoro e vacanze): Open 20/12/2026 e calendario: 5 feste nel weekend (25/4, 1/5, Ferragosto, Natale, Santo Stefano); Epifania 10 giorni con 4 di ferie, 2 giugno e Immacolata 9 con 4, fine anno 9 con 5; Capodanno, Pasquetta, San Francesco, Ognissanti 3 giorni senza ferie.
  - 15:00 **P45 pressa** "Sabato: chi si salva?" (nero): pomodoro, budino, panettone, smartphone, cellulare.
  - 18:30 **D107 giocatori più preziosi della Serie A** (countdown, carta, pubblico calcio): Transfermarkt via Sky Sport 22/12/2026: Nico Paz 100, Lautaro 80, Yildiz 75, Pio Esposito 70, Ramón e Malen 65, Bastoni, Koné e Moreira 60, Højlund 55 (anche Baturina a 55).
  - 21:15 **D108 finali di Sanremo** (asse, arancio, pubblico TV e musica): Auditel, spettatori medi della finale: 2026 11.022.000 (68,8%), 2025 13.427.000 (Total Audience, Il Fatto Quotidiano), 2024 14.301.000 (74,1%) e 2023 12.256.000 (Open), 2022 13.380.000 e 2021 11.477.000 (AGI).
- Fonti lette senza esito: Centro Meteo Italiano sugli ascolti di Sanremo (solo prime serate e share).
- Calendario pieno fino al 2/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 3/1/2027.

## 28/12/2026 (controllo automatico del mattino)
- Post del 27/12 (spumante, pressa, ranking ATP, Doomsday) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D81 (24/12), D73 (20/12) e il Netflix del 17/12 ancora a 0 nelle statistiche ma pubblicati: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 117,5. Migliore del 27/12: P39 pressa 120 (57,8% oltre 3 s, 7,7 s) e D90 Doomsday 119 (hype, 6,4 s). Peggiore D88 spumante 23 (barre), poi D89 tennis 82.
- Cambiato in base ai dati: nessuna soglia superata (D88 sotto la metà della mediana ma una sola uscita), piano invariato; spiegone e sfida ancora fuori. Il 21:15 del 3/1 va all'hype, il template di dati che ha tenuto meglio ieri. Copertina delle medaglie con un titolo diverso dal numero.
- Programmati il 3/1/2027 (video dal commit e40a932):
  - 12:30 **D109 nomi dei nati nel 2025** (barre, carta, pubblico società e famiglia): Istat, nati nel 2025, via Sky TG24 (10/11/2026) e Focus Junior (18/12/2026): Leonardo 5.895, Edoardo 5.485, Sofia 4.389, Tommaso 4.237, Alessandro 4.082, Francesco 4.010, Aurora 3.956, Lorenzo 3.798, Mattia 3.719, Ginevra 3.686, Gabriele 3.671, Vittoria 3.626.
  - 15:00 **P46 pressa** "Domenica: chi tiene duro?" (nero): anguria, pallina dell'albero, uovo, lattina, cellulare.
  - 18:30 **D110 medaglie di Milano Cortina 2026** (countdown, carta, pubblico sport): medagliere finale via Sky TG24 (22/2/2026), per medaglie totali: Norvegia 41, Stati Uniti 33, Italia 30 (10-6-14), Germania 26, Giappone 24, Francia e Svizzera 23, Paesi Bassi 20, Svezia e Austria 18; record precedente dell'Italia 20 (Lillehammer 1994).
  - 21:15 **D111 Lotteria Italia** (hype, nero, pubblico gioco e TV): biglietti venduti 2025-26 circa 9,6 mln e 2024-25 8,6 mln (Agimeg via Milano Finanza, 5/1/2026), 2021-22 quasi 6,4 mln e record 1988 37,4 mln (Agipronews via La Nazione, 5/1/2023), 2026-27 stima sotto i 9 mln, -6/-8% (Agipronews via Fanpage, 24/12/2026).
- Fonti lette senza esito: calciomercato.com sugli abbonati della Serie A (solo 2024/25), Sky Sport sugli stipendi degli allenatori 2026/27 (lista di agosto, superata dagli esoneri), comunicato ADM sulla Lotteria 2023 (senza biglietti venduti).
- Calendario pieno fino al 3/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 4/1/2027.

## 29/12/2026 (controllo automatico del mattino)
- Post del 28/12 (durata dei saldi, pressa, posti vacanti, Serie A nel 2026) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D81 (24/12), D73 (20/12) e il Netflix del 17/12 ancora a 0 nelle statistiche ma pubblicati: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 116,5. Migliore del 28/12: P40 pressa 127 con la tenuta più alta di sempre (73,0% oltre 3 s, 9,8 s). Peggiore D91 saldi 19 (barre), secondo 12:30 di fila crollato dopo D88 spumante (31).
- Cambiato in base ai dati: nessuna soglia superata; niente `barre` il 4/1 (già 1/1, 2/1 e 3/1, ultime uscite deboli) e consumi e prezzi in pausa fino al 7/1. Pressa che apre con un oggetto che si rompe subito (l'uovo), come P40. Ganci del calciomercato e una frase del cinema accorciati dopo i fotogrammi (andavano su tre righe).
- Programmati il 4/1/2027 (video dal commit 43e4d7e):
  - 12:30 **D112 incassi del cinema** (asse, carta, pubblico cinema): Cinetel, 2026 al 27/12 643,3 mln € e 2019 635,9 (Boxofficebiz 28/12/2026), 2025 496,6 (L'Adige), 2024 493,9 (Cinemaitaliano.info), 2023 495,7 (LaPresse 10/1/2024); biglietti 2026 83,9 mln (+28%), 2019 97,6 mln.
  - 15:00 **P47 pressa** "Lunedì: chi ne esce vivo?" (nero): uovo, smartphone, pallina antistress, pomodoro, cellulare.
  - 18:30 **D113 colpi di gennaio più cari** (countdown, carta, pubblico calcio): Sky Sport 14/1/2026: Vlahovic 83,5, Kulusevski 39, Paquetá 38,4, Piatek 35, Giménez 30,2, Eriksen 27, Rovella 26, Robinio Vaz 25 (bonus compresi, confermato da Sky Sport 3/2/2026), Seedorf e Lobotka 24; escluso il prestito con riscatto di Malen. Mercato 28/12/2026-1/2/2027 (Fanpage 21/12/2026).
  - 21:15 **D114 Minecraft** (hype, nero, pubblico gaming): oltre 425 mln di copie (Asha Sharma, Xbox, 26/9/2026, via 4Gamers); abitanti Italia 58.907.354 (Istat al 31/12/2025, comunicato 17/12/2026), USA 341.145.670 (Census al 1/1/2025), UE 450,4 mln (Eurostat al 1/1/2025).
- Fonti lette senza esito: RDS e Open sulle sigarette 2027 (prezzi per marca non ancora decisi, manovra non definitiva), BusinessOnline sulle pensioni 2027 (fasce della manovra non definitive), Sky TG24 sulla Befana (dati 2026, non adatti al template), NIQ su GTA VI (già usato), Census sulla popolazione al 1/1/2027 (esce il 31/12).
- Calendario pieno fino al 4/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 5/1/2027.

## 30/12/2026 (controllo automatico del mattino)
- Post del 29/12 (casa con 200 mila euro, pressa, film della stagione, novembre a +2 gradi) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D81 (24/12), D73 (20/12) e il Netflix del 17/12 ancora a 0 nelle statistiche ma pubblicati: lettura mancante.
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 115,5. Migliore del 29/12: P41 pressa 115 (64,2% oltre 3 s, 8,3 s). Peggiori D95 film della stagione 6 (punti) e D94 casa 13 (barre): giornata più debole del periodo per i Reel di dati, con aperture sotto il 30% oltre 3 s.
- Cambiato in base ai dati: il `barre` ha 3 uscite di fila sotto la metà della mediana (se D104 del 1/1 resta sotto 58 esce per una settimana); niente `barre` né `punti` il 5/1, al loro posto classifica3d e countdown. Pressa che apre con il pomodoro, come P40. Casa aggiunta a consumi e prezzi in pausa fino al 7/1. Template `hype`: valori oltre il miliardo in "mld".
- Programmati il 5/1/2027 (video dal commit 19fbacd):
  - 12:30 **D115 occupazione in UE** (classifica3d, carta, pubblico lavoro): Eurostat, tasso di occupazione 20-64 anni 2025 (comunicato 17/4/2026 via LaPresse e Format Research; altri paesi dal database lfsi_emp_a): Paesi Bassi 83,4, Svezia 81,8, Germania 81,1, Portogallo 79,6, Polonia 78,8, UE 76,1, Francia 75,4, Spagna 72,4, Grecia 71,0, Romania 69,0, Italia 67,6 (donne 58,0). Escluso Malta (83,6 nel comunicato, 83,9 nel database).
  - 15:00 **P48 pressa** "Befana: chi resta intero?" (nero): pomodoro, pallina dell'albero, budino, lattina, cellulare.
  - 18:30 **D116 valore delle rose di Serie A** (countdown, carta, pubblico calcio): Transfermarkt di dicembre via Sky Sport 23/12/2026: Inter 713, Como 623, Juventus 563, Roma 550, Milan 549, Atalanta 427, Napoli 381, Lazio 356 (+101 da settembre), Fiorentina 330, Bologna 224; ultimo il Lecce 82.
  - 21:15 **D117 Bad Bunny su Spotify** (hype, nero, pubblico musica): Spotify Wrapped 2026 via Rolling Stone Italia ed Euronews (2/12/2026): oltre 19,5 mld di stream, oltre 780 mln di utenti; Italia 58.907.354 (Istat al 31/12/2025, comunicato 17/12/2026), mondo 8,2 mld (US Census Bureau, luglio 2026).
- Fonti lette senza esito: Motor1, Fleet Magazine e HDmotori sulle auto più vendute gennaio-novembre (classifica progressiva incompleta), Affaritaliani sui programmi TV più visti del 2026 (senza fonte dei dati), Macitynet su ChatGPT (solo stime), Selectra sullo streaming 2026 (punteggi FlixPatrol, non spettatori), Istat sulla popolazione per regione (dati regionali incompleti), Eurostat Statistics Explained (in manutenzione fino al 4/1).
- Calendario pieno fino al 5/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 6/1/2027.

## 31/12/2026 (controllo automatico del mattino)
- Post del 30/12 (matrimoni in UE, pressa, classifica F1, Switch 2) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D99 Switch 2 ancora a 0 nelle statistiche dopo 12 ore (pubblicato: lettura mancante, come D81, D73 e il Netflix del 17/12).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 115. Migliore del 30/12: P42 pressa 122 (64,6% oltre 3 s, 8,0 s). Peggiore D98 Formula 1 19 (countdown): secondo 18:30 di fila crollato dopo D95 (6). D97 matrimoni 105, D96 risalito a 91.
- Cambiato in base ai dati: nessuna soglia superata. Il 6/1 tre pubblici nuovi (animali, viaggi, scuola) per allargare il bacino; niente `hype` (già quattro giorni di fila dal 2/1 al 5/1), niente `barre` né `punti`. Pressa che apre con l'uovo. Gancio della pressa accorciato dopo i fotogrammi.
- Programmati il 6/1/2027 (video dal commit a281eb3):
  - 12:30 **D118 cani in Europa** (classifica3d, carta, pubblico animali): FEDIAF Facts & Figures 2026, dati 2024: Regno Unito 13,4 mln, Germania 10,5, Francia 9,7, Italia 9,0, Polonia 8,28, Spagna 6,96, Romania 4,26, Paesi Bassi 1,67; gatti in Italia 11,9 mln.
  - 15:00 **P49 pressa** "Epifania: chi cede?" (nero): uovo, budino, panettone, pallina dell'albero, cellulare.
  - 18:30 **D119 città più visitate** (countdown, carta, pubblico viaggi): Euromonitor Top 100 City Destinations Index (5/12/2025) via Time Out, Quotidiano.net e Aviation A2Z: Bangkok 30,3 mln, Hong Kong 23,2, Londra 22,7, Macao 20,4, Istanbul 19,7, Dubai 19,5, La Mecca 18,7, Antalya 18,6, Parigi 18,3, Kuala Lumpur 17,3; nessuna italiana nella top 10.
  - 21:15 **D120 abbandono scolastico** (asse, arancio, pubblico scuola): Eurostat 2025 via Euronews (16/6/2026) e Il Sole 24 Ore (5/6/2026): Romania 15,5%, Germania 13,1, Spagna 12,8, media UE 9,1, Italia 8,2, Irlanda 3,6, Grecia 3,0, Croazia 2,1; obiettivo UE 2030 sotto il 9%.
- Fonti lette senza esito: ISPreview/Ookla sulla banda larga (Italia assente), Eunews e Orizzonte Scuola sulle competenze digitali (valori discordanti), Panorama/CIES sull'età delle rose (ottobre 2025), Calcio e Finanza sugli spettatori (già usato in D47), Sky Sport sul ranking UEFA (fermo al 21/10), Il Sole 24 Ore ed Euronews sull'età delle madri, Teleborsa sul rischio di povertà (pochi paesi).
- Calendario pieno fino al 6/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 7/1/2027.

## 1/1/2027 (controllo automatico del mattino)
- Post del 31/12 (chi entra prima nel 2027, pressa, bomber del 2026, Capodanno in TV) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D99 Switch 2 ancora a 0 nelle statistiche (pubblicato: lettura mancante).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 115. Migliore del 31/12: D100 Capodanno nel mondo 127 (barre, 45,9% oltre 3 s), che chiude la serie negativa del `barre`. P43 pressa 126 (67,0%, 9,2 s). D102 Capodanno in TV 38 dopo 12 ore, ma con il primo salvataggio da settimane.
- Cambiato in base ai dati: il `barre` resta nel piano. Finita la pausa di consumi e prezzi: tornano il 7/1 con i carburanti, non con i saldi. Pensioni come pubblico nuovo. Pressa che apre con il pomodoro.
- Programmati il 7/1/2027 (video dal commit 12e87dd):
  - 12:30 **D121 gasolio in Europa** (barre, carta, pubblico auto e carburanti): Weekly Oil Bulletin della Commissione UE, settimana del 7/12/2026, via fuel-prices.eu (10/12/2026): Finlandia 2,472, Italia 2,171, Paesi Bassi 2,150, Belgio 2,121, Germania 2,101 ... Spagna 1,695, Polonia 1,594, Malta 1,210; media UE 1,948; benzina in Italia 1,895. Coerente con MIMIT via Teleborsa (29/12/2026: gasolio self 2,120).
  - 15:00 **P50 pressa** "Giovedì: chi regge?" (nero): pomodoro, pallina antistress, anguria, budino, cellulare.
  - 18:30 **D122 pensioni +3,2%** (asse, carta, pubblico pensioni): decreto sulla perequazione in Gazzetta il 24/11/2026 (Informazione Fiscale 25/11/2026, QuiFinanza 9/12/2026): +3,2% pieno fino a 4 volte il minimo (2.447,40 €); aumenti lordi da 24 € (750 €) a 72 € (2.250 €).
  - 21:15 **D123 Game Awards** (hype, nero, pubblico gaming): 205 mln di livestream dello show completo nel 2026, 171 nel 2025, 45,2 nel 2019, 1,9 nel 2014 (Geoff Keighley 17/12/2026 via Multiplayer.it e Gaming.net).
- Fonti lette senza esito: Motor1 sui pedaggi 2027 (aumento del 2,1% solo richiesto), Sorrisi e Ultime Notizie Flash sugli ascolti del Capodanno 2027 (dati non ancora usciti), Quotidiano Sanità e Format Research sulla speranza di vita (medie UE diverse), Sky TG24 e AGI sulla pasta (valori discordanti), YouTube sul Mondiale 2026 (dati di luglio, non attuali).
- Calendario pieno fino al 7/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 8/1/2027.

## 2/1/2027 (controllo automatico del mattino)
- Post del 1/1 (età mediana in UE, pressa, buoni propositi, Capodanno a Rio) tutti pubblicati, nessuno in errore; quelli di oggi in attesa. Nessuna riprogrammazione. D99 Switch 2 ancora a 0 nelle statistiche (pubblicato: lettura mancante).
- Analisi 14 giorni (dettagli in `analisi.md`): mediana 115. Migliori del 1/1: P44 pressa 125 (63,6% oltre 3 s, 8,9 s) e D105 Capodanno a Rio 125 (49,5%). D102 Capodanno in TV salito a 135, il Reel di dati più visto del periodo. Peggiore D104 buoni propositi 9 (barre, 18:30): terzo crollo alle 18:30 in quattro giorni.
- Cambiato in base ai dati: alle 18:30 solo ganci con un numero o un contrasto nel primo secondo e niente `barre` in quello slot per una settimana; l'8/1 niente `barre` né `hype`. Pubblici nuovi: caffè, tennis, salario minimo. Pressa che apre con la lattina. In `base.js` nuovo campo `migliaia` (numeri a 4 cifre con il punto).
- Programmati l'8/1/2027 (video dal commit aa638e0):
  - 12:30 **D124 caffè al bar** (asse, carta, pubblico cibo e prezzi): Osservatorio prezzi del MIMIT, giugno 2026, via Altroconsumo (1/10/2026): Bolzano 1,51 €, Pescara 1,49, Trieste 1,44, Torino 1,38, Milano 1,27, Napoli 1,24 (0,90 nel 2021), Roma 1,19, Catanzaro 1,08.
  - 15:00 **P51 pressa** "Venerdì: chi crolla?" (nero): lattina, budino, pomodoro, pallina antistress, cellulare.
  - 18:30 **D125 montepremi del tennis 2026** (countdown, carta, pubblico sport): Sky Sport 31/12/2026: Zverev 21,44 mln $, Alcaraz 14,68, Sinner 11,6, Shelton 9,76, Medvedev 8,15, Musetti 8,09 (6 dal Six Kings Slam), Fils 6,27, Tiafoe 5,84, De Minaur 5,73, Djokovic 5,57; Cobolli 11° con 5,36.
  - 21:15 **D126 salario minimo in UE** (classifica3d, arancio, pubblico lavoro): Eurostat, luglio 2026, via Euronews (4/8/2026): Lussemburgo 2.771 €, Germania 2.343, Paesi Bassi 2.338, Belgio 2.234, Francia 1.867, Slovenia 1.482, Spagna 1.425, Polonia 1.119, Portogallo 1.073, Croazia 1.050, Bulgaria 620; senza salario minimo Italia, Danimarca, Svezia, Austria, Finlandia.
- Fonti lette senza esito: FirstOnline, Notizie.it, Teleborsa sulle Borse 2026 (valori discordanti), Sky TG24, Milano Finanza, Movieplayer e ComingSoon sui film del 2026 (top 10 incompleta o con cifre "circa"), Eunews sull'inflazione di novembre (solo 7 paesi), Italpress sul turismo (testo non disponibile).
- Calendario pieno fino all'8/1/2027 (4 Reel al giorno). Prossimo rifornimento: dal 9/1/2027.
