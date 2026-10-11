[English](README.en.md) · **Italiano** · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Română](README.ro.md) · [Polski](README.pl.md)

# R.AI.O.D.

**Research AI Open Source Developers**  
*Intelligenza distribuita · Conoscenza condivisa · Open source*

## Manifesto e roadmap preliminare — v0.2

### La visione

R.AI.O.D. è una proposta di iniziativa comunitaria, aperta e senza scopo di lucro per studiare la possibilità di costruire un’infrastruttura di intelligenza artificiale distribuita usando risorse informatiche già esistenti.

Computer inutilizzati, workstation, piccoli server e dispositivi eterogenei potrebbero contribuire volontariamente a una rete cooperativa, mantenendo il controllo locale delle risorse e dei dati. L’obiettivo non è imitare un datacenter commerciale né promettere una “AI globale”, ma verificare con esperimenti riproducibili un’architettura alternativa basata su calcolo distribuito, conoscenza condivisa e, solo dove dimostrato sostenibile, apprendimento cooperativo.

Il progetto distingue tra ipotesi, prototipi e risultati verificati. Sicurezza, privacy, consumo energetico, governance e utilità devono essere misurati, non presunti.

### Strategia C — sviluppo parallelo minimo

La v0.2 sviluppa insieme due componenti inseparabili:

1. **Worker minimo:** esegue solo lavori limitati, dichiarati e riproducibili, con consenso revocabile, controllo locale e limiti espliciti di CPU, memoria, spazio, rete e tempo.
2. **Registro verificabile dei lavori:** registra identificativo, specifica, input, versione del software, assegnazione, stato, output, evidenze di verifica e tempi, evitando dati personali non necessari.

Il worker senza registro produrrebbe risultati difficili da controllare; il registro senza worker resterebbe teorico. Svilupparli insieme permette di verificare presto affidabilità, provenienza e riproducibilità. Un coordinatore leggero può assegnare lavori, ma non deve diventare proprietario dei dati locali né un punto di fiducia non documentato.

### Primo esperimento verificabile

Il primo traguardo non è eseguire o addestrare grandi modelli. È dimostrare che pochi nodi eterogenei possono completare un lavoro innocuo e indipendente, interrompersi e riprendere, produrre output identificabili e consentire una verifica indipendente. Specifica del lavoro, hash degli artefatti, versioni ed esito della verifica devono essere registrati. I log devono essere minimizzati e privi di segreti o dati personali.

## Roadmap

### Fase 0 — Adesioni e censimento volontario

- Pubblicare il manifesto e raccogliere manifestazioni d’interesse senza impegno.
- Censire in forma anonima o pseudonima hardware, competenze, connettività, disponibilità ed energia.
- Definire metriche, modello delle minacce, regole di governance iniziali e criteri di arresto.

**Risultato atteso:** quadro realistico delle risorse e protocollo sperimentale revisionabile.

### Fase 1 — Worker minimo e registro verificabile

- Specificare protocollo, formato dei lavori e stati del registro.
- Realizzare worker e coordinatore sperimentali con isolamento e limiti di risorse.
- Gestire interruzioni, duplicazione controllata, nodi offline e risultati non validi.
- Verificare output indipendentemente e misurare prestazioni, rete ed energia.

**Risultato atteso:** prova riproducibile che un piccolo gruppo di computer collabora in modo controllabile.

### Fase 2 — Rete volontaria distribuita

- Ammettere nodi remoti in modo controllato con comunicazioni autenticate e cifrate.
- Pianificare lavori secondo capacità, disponibilità e preferenze locali.
- Applicare sandbox, aggiornamenti verificabili, revoca e risposta agli incidenti.
- Studiare resistenza a nodi inattendibili, risultati falsi e indisponibilità.

**Risultato atteso:** rete sperimentale funzionante con partecipanti intermittenti senza sacrificare controllo locale e verificabilità.

### Fase 3 — Memoria e conoscenza cooperativa

- Conservare memoria locale e condividere conoscenza solo esplicitamente e volontariamente.
- Registrare provenienza, consenso, versioni, evidenze e condizioni di riuso.
- Validare e deduplicare i contributi, consentendo correzione o revoca quando applicabile.
- Valutare l’integrazione con modelli e strumenti AI aperti.

**Risultato atteso:** base di conoscenza cooperativa senza centralizzare automaticamente dati privati.

### Fase 4 — Ricerca sull’apprendimento distribuito

- Valutare apprendimento federato e tecniche compatibili con l’hardware disponibile.
- Studiare aggregazione, sincronizzazione, attacchi, privacy e protezione dei contributi.
- Confrontare benefici misurati con costi energetici, computazionali e di rete.

**Risultato atteso:** evidenza sperimentale sulle forme di apprendimento cooperativo utili e sostenibili.

Il raggiungimento di una fase non garantisce la fattibilità della successiva. Ogni fase può concludersi con un risultato negativo documentato.

## Requisiti indicativi del worker iniziale

| Risorsa | Minimo sperimentale | Consigliato |
|---|---|---|
| CPU | x86-64 o ARM64, 2 core | 4+ core |
| RAM | 2 GB | 8 GB o più |
| Spazio libero | 5 GB | 20 GB o più |
| Sistema | Linux 64 bit | Linux aggiornato |
| Rete | connessione in uscita | connessione stabile |
| GPU | non necessaria | opzionale |
| Disponibilità | anche occasionale | alcune ore al giorno |

Sono soglie per lavori iniziali leggeri e indipendenti, non per grandi modelli linguistici. Potranno cambiare dopo i test; hardware inferiore può comunque essere segnalato per futuri ruoli di supporto.

## Principi fondamentali

1. Partecipazione libera, informata e revocabile.
2. Codice, protocolli e decisioni documentati apertamente, con licenze esplicite da definire.
3. Proprietà e controllo locale delle risorse.
4. Minimizzazione dei dati e nessuna raccolta automatica di dati personali.
5. Sicurezza per progettazione, isolamento, provenienza e verifica indipendente.
6. Riutilizzo dell’hardware solo quando tecnicamente ed energeticamente sensato.
7. Documentazione pubblica, metriche leggibili e procedure riproducibili.
8. Nessuna dipendenza obbligatoria da un singolo fornitore commerciale di AI.
9. Governance trasparente, contestabile e resistente alla concentrazione del potere.
10. Nessun risultato o beneficio dichiarato senza evidenze proporzionate.

## Invito alla partecipazione

Cerchiamo persone interessate a ricerca, sviluppo, sicurezza, traduzione, governance, sperimentazione e valutazione critica. Nella fase iniziale non sono richiesti investimenti, donazioni di hardware o installazioni.

La prima domanda resta semplice: **quante risorse e quante competenze potremmo mettere insieme, volontariamente, per verificare questa idea?**

*R.AI.O.D. — Dalla potenza di calcolo inutilizzata all’intelligenza condivisa.*
