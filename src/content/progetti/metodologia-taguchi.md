---
titolo: "Metodologia di Taguchi: progettazione robusta degli esperimenti"
tipo: "universitario"
inizio: 2026
fine: 2026
strumenti: ["R", "DoE.base", "ggplot2"]
ruolo: "Autore unico. Progetto individuale svolto in Erasmus all'Universidad de Granada"
risultato: "Con 9 combinazioni invece di 27, il metodo individua la temperatura del forno che rende il processo più stabile (dati simulati)"
tag: ["statistica", "disegno degli esperimenti", "simulazione", "qualità", "R"]
report: "/report/metodologia-taguchi.pdf"
immagine: "/immagini/taguchi-robustezza.png"
in_evidenza: false
bozza: false
---

## Problema
Come si progetta un processo che resti stabile anche quando cambiano le condizioni esterne? L'esempio è la cottura di biscotti: forno, tempo e farina si scelgono, il clima no. Cerco la ricetta che ne risente meno.

## Approccio e metodo
Ho applicato il metodo di Taguchi a dati simulati in R. La funzione di perdita quadratica dà un costo a ogni scostamento dall'obiettivo. Una matrice interna L9 combina i tre fattori controllabili, una esterna 2x2 i due di rumore: 36 osservazioni, riassunte dal rapporto segnale/rumore (S/N).

## Risultato
A 185 °C il rapporto S/N medio è circa 53 dB, contro 29 dB a 170 e 200 °C. Questo vantaggio era impostato nella simulazione e il metodo lo ha ritrovato. Limite: nella L9 gli effetti principali si confondono con le interazioni.

## Cosa ho imparato
So pianificare esperimenti con matrici ortogonali, distinguere fattori controllabili e di rumore e valutare la robustezza di un processo.
