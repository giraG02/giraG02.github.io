---
titolo: "Investigatore Appalti: anomalie negli appalti pubblici con il machine learning"
tipo: "universitario"
inizio: 2025
fine: 2026-05
strumenti: ["R", "SQL", "DuckDB", "Arrow", "H2O", "isotree", "ranger"]
ruolo: "Progetto di gruppo con R. Forte, M. Nascimben, P. Zannini"
risultato: "Sull'insieme di verifica, un appalto sospetto ogni 5-6 controllati, contro uno ogni 30 scegliendo a caso"
tag: ["machine learning", "anomaly detection", "R", "SQL", "appalti pubblici"]
report: "/report/investigatore-appalti.pdf"
in_evidenza: false
bozza: false
---

## Problema
Le frodi negli appalti pubblici sono rare e non hanno una firma unica: i controlli a caso trovano poco.

## Approccio e metodo
Su dati ANAC e AIDA, gestiti in R e SQL, abbiamo usato come etichette 8.410 CIG sospetti ricavati da fonti giuridiche. Su 900.000 appalti senza segnalazioni abbiamo addestrato quattro modelli: 26 red flag, Isolation Forest, autoencoder e una Random Forest sul ribasso atteso. Soglie scelte con l'F2 in convalida, risultati misurati su un insieme di verifica separato.

## Risultato
Il voto di maggioranza dei modelli ML segnala il 9% dei CIG e trova il 51% delle frodi etichettate: precisione 5,6 volte quella del caso. Le red flag da sole non battono il caso; come filtro sugli allarmi ML alzano la precisione al 22%. È un supporto alle verifiche, non una prova di illeciti.

## Cosa ho imparato
Valutare un sistema di anomaly detection su classi sbilanciate confrontandolo con il caso, e scegliere metrica e soglia in base al costo di un'ispezione.
