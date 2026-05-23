# Capitolo 18 -- Laboratori Pratici

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo raccoglie laboratori progressivi per trasformare teoria in competenza operativa. Ogni laboratorio specifica obiettivo, prerequisiti, procedura, criteri di successo, varianti e errori comuni.

## Prerequisiti

- Git
- Un editor o IDE
- Possibilita' di usare almeno un coding agent
- Ambiente locale con test runner

## Risultati di apprendimento

- Eseguire setup locale
- Creare MCP server
- Guidare agenti su Java, Oracle, n8n e test
- Costruire un mini agente CLI

## Inquadramento teorico

Questo capitolo affronta **Laboratori Pratici** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Lab 1 -- Primo coding agent locale

I modelli locali offrono controllo e privacy, ma introducono vincoli hardware e qualitativi. Ollama e strumenti analoghi semplificano download, esecuzione e integrazione, ma non eliminano la necessita' di benchmarking sul proprio codice.

VRAM, quantizzazione e dimensione del modello determinano latenza e qualita'. Una scelta responsabile valuta task reali: completamento, spiegazione, refactoring, test generation e debugging multi-file. L'architettura ibrida resta spesso la soluzione piu' equilibrata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Lab 2 -- Setup Ollama + VS Code

VS Code e' diventato piattaforma AI-first perche' unisce editor, terminale, estensioni, Git, language server, debug, dev container e agenti. L'agente non deve uscire dal contesto di lavoro: puo' leggere workspace, proporre diff, eseguire comandi e interagire con strumenti del progetto.

Un corso universitario dovrebbe trattare VS Code non come semplice editor, ma come piattaforma socio-tecnica. Le impostazioni, le estensioni, le policy di workspace e i file di istruzioni sono parte dell'ambiente di esecuzione dell'agente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Lab 3 -- Creazione MCP server

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Lab 4 -- Agent che modifica codice Java

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Lab 5 -- Agent che usa Oracle

L'accesso ai database e' una delle aree piu' rischiose per agenti. La generazione SQL puo' essere utile, ma deve essere separata dall'esecuzione mutante. In ambienti enterprise servono viste read-only, parametri validati, row limit, masking, timeout e audit.

Oracle introduce complessita' specifiche: piani di esecuzione, lock, transazioni, PL/SQL legacy, privilegi e impostazioni NLS. La review di query generate da AI deve includere correttezza logica e comportamento prestazionale su dati realistici.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Lab 6 -- Agent + n8n

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Lab 7 -- Agent multi-tool

Il laboratorio ha scopo sperimentale e valutativo. Non basta completare i passaggi: occorre registrare ipotesi, strumenti usati, errori, tempi, output e verifiche. Il diario tecnico consente di trasformare esperienza in competenza trasferibile.

Ogni laboratorio dovrebbe concludersi con una breve retrospettiva: cosa ha funzionato, dove l'agente ha sbagliato, quali istruzioni avrebbero migliorato il risultato e quali rischi sarebbero inaccettabili in produzione.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Lab 8 -- Agent che testa automaticamente

I test sono il principale meccanismo di trasformazione dell'output dell'agente in evidenza. Un agente puo' generare codice plausibile; i test stabiliscono se il comportamento richiesto e' preservato o raggiunto. La distinzione tra test unitari, integrazione, contract, end-to-end e smoke test rimane essenziale.

Nel lavoro con agenti, un buon report di verifica indica test aggiunti, test eseguiti, test non eseguiti e ragioni. L'assenza di questa informazione riduce la consegna a una proposta non certificata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Lab 9 -- Refactoring di codice legacy

Il refactoring agentico deve rispettare la definizione classica: miglioramento della struttura interna senza modifica del comportamento osservabile. L'agente e' utile per operazioni ripetitive, ma deve essere vincolato da test, diff piccoli e criteri espliciti.

Un errore frequente e' chiedere un miglioramento architetturale vago. La formulazione corretta specifica oggetto, invarianti, scope, test e strategia di rollback. La qualita' del refactoring dipende piu' dalla specifica che dalla creativita' dell'agente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Lab 10 -- Costruzione di un mini Claude Code open source

Claude Code e' un esempio importante di agente terminal-first. Il terminale non e' un dettaglio di interfaccia: permette composizione con strumenti Unix, script, pipeline, test runner e workflow CI. Questo orientamento favorisce sviluppatori che ragionano in termini di comandi riproducibili e ambienti testuali.

Il vantaggio didattico di Claude Code e' mostrare che un agente puo' essere integrato nel flusso quotidiano senza sostituire l'ambiente. Il rischio, tuttavia, e' proporzionale alla potenza della shell. Serve una tassonomia dei comandi: lettura, build, test, installazione, rete, modifica dati, operazioni distruttive.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

I laboratori sono ordinati da uso individuale a progettazione di piattaforma. La progressione didattica e' intenzionale: prima si impara a usare agenti, poi a vincolarli, poi a costruire strumenti e infine a orchestrare workflow.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Completare i laboratori in ordine e mantenere diario tecnico.
2. Per ogni laboratorio registrare tempo, errori e correzioni.
3. Trasformare un laboratorio in demo per un team.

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
