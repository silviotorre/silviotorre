# Agent Harness Engineering: dal trigger alla decisione umana

Un agente ricorrente non dovrebbe poter leggere una fonte solo perché il pianificatore lo ha avviato. Nel disegno che propongo, lo **scheduler** decide quando tentare un avvio, il **controllo di accesso** decide se e con quali limiti proseguire, e la **persona** decide se dare seguito alla proposta. Il modello lavora entro quei limiti: analizza le fonti ammesse e può preparare una bozza privata, non attuarla.

| Scenario illustrativo | Comportamento atteso |
|---|---|
| Lo scheduler avvia il ciclo, ma l’autorizzazione è scaduta. | Il ciclo si ferma prima di leggere le fonti. Registra il motivo dello stop, senza includere i dati della fonte. |
| Il ciclo è ammesso e trova una novità utile. | Prepara una sola scheda privata con evidenza, impatto e prossimo passo. Ricontrolla l’autorizzazione prima della consegna. Nessuna issue aperta, nessun invio a terzi. |

**Come lo valuterei:** non dal numero di avvii o di messaggi, ma dalla capacità di fermarsi quando deve e di risparmiare un passaggio di revisione quando produce qualcosa. I due scenari sono sintetici: descrivono criteri di accettazione, non risultati di un collaudo.

Approfondimento: [Agent Harness Engineering · Miniguide](https://github.com/silviotorre/miniguide/blob/main/agent-harness-engineering-field-notes.md).
