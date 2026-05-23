# Capitolo 10 -- Agenti per Automazione e Workflow

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo colloca i coding agent nel piu' ampio ecosistema dell'automazione: n8n, UiPath, LangChain, LangGraph, orchestrazione, human-in-the-loop, retry, fallback e agenti schedulati. L'obiettivo e' distinguere workflow deterministici e autonomia agentica.

## Prerequisiti

- Concetti di workflow automation
- Nozioni di API e integrazioni SaaS
- Esperienza con job schedulati o pipeline

## Risultati di apprendimento

- Progettare workflow agentici controllabili
- Scegliere tra workflow grafico e agente autonomo
- Implementare human-in-the-loop
- Definire retry, fallback e resilienza

## Inquadramento teorico

Questo capitolo affronta **Agenti per Automazione e Workflow** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. n8n

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. UiPath e agenti AI

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Agent orchestration

I sistemi multi-agent distribuiscono lavoro tra ruoli. Il beneficio e' specializzazione; il costo e' coordinamento. Un orchestratore deve assegnare task, mantenere stato, risolvere conflitti e imporre criteri di stop.

La memoria condivisa deve essere sintetica e verificabile: obiettivi, decisioni, file modificati, blocchi e test. Senza struttura, piu' agenti generano rumore conversazionale invece di qualita'.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. LangChain

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. LangGraph

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Workflow grafici vs agenti autonomi

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Sistemi human-in-the-loop

Il tema "Sistemi human-in-the-loop" va interpretato all'interno del capitolo "Agenti per Automazione e Workflow" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Retry, fallback e resilienza

Il tema "Retry, fallback e resilienza" va interpretato all'interno del capitolo "Agenti per Automazione e Workflow" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Agenti schedulati

Il tema "Agenti schedulati" va interpretato all'interno del capitolo "Agenti per Automazione e Workflow" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Multi-tool orchestration

I sistemi multi-agent distribuiscono lavoro tra ruoli. Il beneficio e' specializzazione; il costo e' coordinamento. Un orchestratore deve assegnare task, mantenere stato, risolvere conflitti e imporre criteri di stop.

La memoria condivisa deve essere sintetica e verificabile: obiettivi, decisioni, file modificati, blocchi e test. Senza struttura, piu' agenti generano rumore conversazionale invece di qualita'.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un workflow di triage issue usa n8n per trigger e notifiche, un agente per classificare il contenuto, GitHub per label e un umano per approvare assegnazioni critiche. Il sistema e' ibrido: deterministico dove possibile, agentico dove serve interpretazione.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Disegnare un workflow con almeno un gate umano.
2. Definire politiche di retry per tool instabili.
3. Confrontare LangGraph e workflow visuale per un processo di release.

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
