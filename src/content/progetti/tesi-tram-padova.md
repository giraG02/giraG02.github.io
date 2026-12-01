---
titolo: "I lavori del tram a Padova: analisi causale sul mercato immobiliare"
tipo: "tesi"
inizio: 2026
fine: 2026-11
strumenti: ["R", "Quarto", "LaTeX", "sf", "Synth", "synthdid", "LowRankQP"]
ruolo: "Autore unico (tesi magistrale, relatore prof. Adriano Paggiaro)"
risultato: "Nei metodi più affidabili l'effetto dei cantieri sui prezzi delle case è piccolo e negativo (da −4 a −15 €/m²) e non distinguibile da zero. Non si vede un effetto, ma non è dimostrato che sia nullo."
tag: ["inferenza causale", "controllo sintetico", "dati panel", "dati spaziali", "R", "Quarto", "LaTeX"]
report: "/report/tesi-tram-padova.pdf"
link:
  - etichetta: "Presentazione (PDF)"
    url: "/report/tesi-tram-padova-presentazione.pdf"
# TODO (Giacomo): codice su GitHub non ancora disponibile, quindi il pulsante è nascosto.
# Quando è pronto, togli il "#" dalle due righe qui sotto e scrivi l'indirizzo vero:
#   - etichetta: "Codice su GitHub"
#     url: "https://github.com/giraG02/DA_INSERIRE"
immagine: "/immagini/tesi-tram-effetto-per-metodo.png"
in_evidenza: false
bozza: false
---

## Problema
Nel 2023 a Padova sono partiti i cantieri di due nuove linee del tram (SIR2 e SIR3). I lavori possono abbassare i prezzi delle case (rumore, strade chiuse) oppure alzarli (attesa del servizio). Ho stimato se c'è un effetto misurabile sul prezzo di compravendita al metro quadro nelle zone attraversate.

## Approccio e metodo
Panel di 40 unità urbane, 2014–2025: 15 attraversate dal tracciato, 25 di controllo. Ho costruito il dataset da quotazioni OMI, indicatori demografici del Comune e confini e tracciato da OpenStreetMap, controllandolo passo per passo. Ho confrontato otto stimatori, dalle differenze nelle differenze al Synthetic DiD. Ho adattato ai dati panel il controllo sintetico penalizzato (Abadie e L'Hour, 2021), pensato per dati cross-section, e proposto il Demeaned SC penalizzato, il modello di riferimento. Con questi dati la penalizzazione scelta è nulla. Inferenza con placebo nello spazio e nel tempo, test leave-two-out e controprove sulle scelte fatte sui dati.

## Risultato
Il Demeaned riproduce molto meglio i prezzi prima dei lavori: l'errore medio scende da 50 €/m² (controllo sintetico classico) a 15 €/m². I metodi più affidabili danno un effetto da −4 a −15 €/m², non distinguibile da zero (Synthetic DiD: IC 95% da −37 a +7,5 €/m²). Con 40 unità e 3 anni dopo l'avvio la potenza è bassa: non si vede un effetto, ma questo non dimostra che sia nullo.

![Errore medio prima dei lavori per quattro varianti del controllo sintetico: 50,4 €/m² il classico, 67,3 il penalizzato in livelli, 31,6 con intercetta ex post, 15,2 il Demeaned SC penalizzato](/immagini/tesi-tram-adattamento-pre.png)

## Cosa ho imparato
So costruire un panel affidabile da fonti eterogenee, confrontare stimatori causali con poche unità trattate e riconoscere quando un risultato dipende da una sola unità.
