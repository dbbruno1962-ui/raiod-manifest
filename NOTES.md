# Note di progetto

## Principio di indipendenza architetturale

RAIOD deve essere progettato, sviluppato e mantenuto attraverso componenti e implementazioni open source, con licenze compatibili con gli obiettivi del progetto.

È consentito utilizzare strumenti, servizi e intelligenze artificiali proprietarie come risorse esterne di supporto allo sviluppo, alla ricerca e all’esecuzione di attività specifiche, purché il loro utilizzo sia facoltativo, autorizzato e documentato.

Nessuna risorsa proprietaria esterna può costituire una dipendenza obbligatoria del nucleo operativo RAIOD, né compromettere la possibilità di eseguire, verificare, modificare e sviluppare autonomamente il sistema.

L’indisponibilità di una risorsa esterna deve comportare, al massimo, una riduzione delle prestazioni o delle capacità accessorie, mai la perdita delle funzionalità fondamentali.

## Test di indipendenza RAIOD — proposto

*Da eseguire quando l’agente di prova sarà disponibile e realizzato.*

Criteri di accettazione:

- servizi proprietari esterni disabilitati;
- avvio e funzionamento del core;
- esecuzione dei lavori locali supportati;
- registro, tracciabilità e verifica dei risultati;
- conservazione dello stato e ripresa dei lavori.

> Questi sono criteri di accettazione da implementare, non verifiche già superate.
