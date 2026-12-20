---
titolo: "Analisi di sopravvivenza su pazienti con tumore al polmone"
tipo: "universitario"
inizio: 2026-05
fine: 2026-06
strumenti: ["R", "R Markdown", "survival", "survminer", "eha", "ggplot2"]
ruolo: "Progetto di gruppo (sei autori), mio contributo: quasi tutta l'analisi in R e la stesura del report"
risultato: "Le donne hanno un rischio di morte più basso del 42% rispetto agli uomini con lo stesso stato fisico (HR 0,58, IC 95% 0,39–0,86)"
tag: ["statistica", "analisi di sopravvivenza", "modello di Cox", "R", "erasmus", "spagnolo"]
link:
  - etichetta: "Dataset lung (pacchetto R survival)"
    url: "https://cran.r-project.org/package=survival"
immagine: "/immagini/km-sesso-lung.png"
in_evidenza: false
bozza: false
---

## Problema
In medicina spesso conta quanto tempo passa prima di un evento, come il decesso. Alcuni pazienti escono dallo studio prima che l'evento accada: di loro sappiamo solo che fino a quel momento erano vivi (censura). Per questo servono metodi specifici. Con il dataset pubblico `lung` del pacchetto R `survival` ho cercato le variabili legate al rischio di morte in pazienti con tumore al polmone avanzato.

## Approccio e metodo
Erasmus all'Universidad de Granada, lavoro svolto in spagnolo in un gruppo internazionale. Ho scartato il modello lineare (residui non normali, censura ignorata) e usato Kaplan-Meier, Nelson-Aalen e test log-rank per sesso. Poi ho stimato un modello di Cox con selezione backward (BIC). Lo stato fisico (ph.ecog) violava la proporzionalità secondo i residui di Schoenfeld, quindi l'ho usato per stratificare.

![Rischio cumulato di morte nel tempo, stima non parametrica](/immagini/rischio-cumulato-lung.png)

## Risultato
![Curve di Kaplan-Meier per sesso: le donne sopravvivono più a lungo (log-rank p = 0,014)](/immagini/km-sesso-lung.png)

Su 167 pazienti (120 decessi) le donne sopravvivono di più: log-rank p = 0,014, HR 0,58 (IC 95% 0,39–0,86). Limiti: eliminare i dati incompleti riduce il campione da 228 a 167. La concordanza è bassa (0,572) e si calcola solo dentro gli strati, quindi non è confrontabile con lo 0,653 del modello completo.

## Cosa ho imparato
So scegliere metodi adatti a dati censurati, verificare le ipotesi del modello di Cox e leggere con cautela le metriche di performance. So condurre un'analisi statistica in spagnolo in un team internazionale.
