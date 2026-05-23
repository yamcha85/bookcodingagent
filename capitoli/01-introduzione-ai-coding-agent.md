# Capitolo 1 -- Introduzione ai Coding Agent

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo introduce la nozione di coding agent come sistema software capace di combinare modelli linguistici, strumenti, contesto e cicli di verifica. La trattazione distingue LLM, assistenti e agenti, ricostruisce l'evoluzione dagli autocomplete agli agenti autonomi e chiarisce opportunita', limiti e criteri d'uso.

## Prerequisiti

- Conoscenza di base di programmazione
- Familiarita' con Git e ambiente di sviluppo
- Nozioni elementari di ciclo di vita del software

## Risultati di apprendimento

- Definire con precisione un coding agent
- Distinguere modello, assistente e agente
- Valutare quando un agente e' adatto a un task
- Riconoscere limiti epistemici, tecnici e organizzativi

## Inquadramento teorico

Questo capitolo affronta **Introduzione ai Coding Agent** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

Un principio accompagnera' l'intero corso: l'affidabilita' di un agente non e' una proprieta' puramente interna al modello. E' una proprieta' emergente dell'intero ambiente: qualita' del repository, chiarezza delle istruzioni, potenza e limiti dei tool, disponibilita' di test, auditabilita' e competenza del supervisore umano.

## Modello concettuale

```text
obiettivo umano
  -> specifica operativa
  -> selezione del contesto
  -> piano dell'agente
  -> uso controllato dei tool
  -> osservazione dei risultati
  -> revisione e verifica
  -> decisione umana responsabile
```

Il modello evidenzia che l'agente non e' un sostituto integrale del processo di sviluppo. E' un acceleratore cognitivo e operativo che deve essere inserito in un sistema di controllo.

## 1. Cos'e un coding agent

Un coding agent e' un sistema software che usa uno o piu' modelli linguistici per perseguire obiettivi di sviluppo attraverso strumenti esterni. La definizione e' intenzionalmente operativa: l'agente non e' identificato dal modello, ma dal ciclo di azione in cui il modello e' inserito. Un agente legge contesto, formula ipotesi, invoca tool, osserva risultati, aggiorna il piano e produce un esito verificabile.

Nel software engineering, questa architettura cambia l'unita' di delega. Non si delega piu' soltanto la produzione di una funzione, ma una porzione di processo: analisi di repository, modifica multi-file, test, sintesi del diff e preparazione della review. Per questo la valutazione di un agente non puo' limitarsi alla correttezza sintattica del codice generato; deve includere tracciabilita', verifiche, reversibilita' e capacita' di rispettare convenzioni.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Differenza tra LLM, AI assistant e AI agent

Un LLM e' il componente predittivo che produce token condizionati dal contesto. Un AI assistant e' una forma di interazione che usa un LLM per rispondere a richieste umane. Un AI agent aggiunge strumenti, stato operativo e politiche di azione. La distinzione e' analoga a quella tra motore, veicolo e pilota automatico limitato: il modello fornisce capacita' generativa, ma l'agente organizza tale capacita' dentro un processo.

Questa distinzione evita un errore frequente: attribuire al modello proprieta' del sistema complessivo. Se un coding agent esegue test, non e' perche' il modello 'sa eseguire' codice, ma perche' il runtime gli ha messo a disposizione un tool controllato. La responsabilita' progettuale riguarda quindi anche l'ambiente, non solo la scelta del modello.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Evoluzione: autocomplete -> copiloti -> agenti autonomi

Il tema "Evoluzione: autocomplete -> copiloti -> agenti autonomi" va interpretato all'interno del capitolo "Introduzione ai Coding Agent" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Perche i coding agent stanno cambiando lo sviluppo software

Il tema "Perche i coding agent stanno cambiando lo sviluppo software" va interpretato all'interno del capitolo "Introduzione ai Coding Agent" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Limiti reali attuali degli agenti

Il tema "Limiti reali attuali degli agenti" va interpretato all'interno del capitolo "Introduzione ai Coding Agent" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Quando usarli e quando evitarli

Il tema "Quando usarli e quando evitarli" va interpretato all'interno del capitolo "Introduzione ai Coding Agent" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un team riceve una issue: 'aggiungere validazione all'anagrafica cliente'. Un assistente tradizionale suggerisce snippet; un coding agent analizza controller, DTO, test e convenzioni del repository, propone un piano, modifica file, esegue test e prepara una sintesi. La differenza non e' nella qualita' della frase generata, ma nella capacita' di chiudere un ciclo operativo verificabile.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Formulare tre task: uno adatto a un agente, uno adatto a chat assistita, uno da evitare.
2. Descrivere i confini di autonomia accettabili per un agente in un repository di produzione.
3. Analizzare una PR generata da AI e distinguere affermazioni dimostrate da affermazioni presunte.

## Domande di autovalutazione

1. Quale parte del capitolo riguarda il modello linguistico e quale riguarda il sistema che lo circonda?
2. Quali decisioni devono rimanere sotto responsabilita' umana?
3. Quali metriche useresti per misurare se l'approccio proposto migliora davvero il processo software?
4. Quali rischi sarebbero accettabili in un progetto didattico ma non in produzione?

## Riferimenti essenziali

- [OpenAI Codex](https://openai.com/codex/)
- [OpenAI, Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/)
- [Anthropic, Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [GitHub Docs, About GitHub Copilot coding agent](https://docs.github.com/en/copilot/concepts/coding-agent/coding-agent)
- [VS Code Docs, Using agents in Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/overview)
- [Model Context Protocol, Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol, Specification architecture](https://modelcontextprotocol.io/specification/2025-06-18/architecture)
