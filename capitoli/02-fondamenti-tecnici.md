# Capitolo 2 -- Fondamenti Tecnici

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo presenta i fondamenti tecnici necessari per comprendere il comportamento dei coding agent: modelli linguistici, token, context window, tool calling, MCP, pianificazione e sistemi multi-step. L'obiettivo e' fornire una base concettuale sufficiente per progettare interazioni affidabili.

## Prerequisiti

- Programmazione in almeno un linguaggio moderno
- Nozioni di API e JSON
- Esperienza minima con terminale e test

## Risultati di apprendimento

- Spiegare il ruolo dei token e della finestra di contesto
- Descrivere il ciclo tool call -> osservazione -> nuova azione
- Comprendere MCP come protocollo di integrazione
- Confrontare agenti single-step e multi-step

## Inquadramento teorico

Questo capitolo affronta **Fondamenti Tecnici** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Come funzionano i Large Language Model

I Large Language Model sono modelli statistici addestrati a rappresentare regolarita' linguistiche e simboliche. Nel codice, tali regolarita' includono sintassi, pattern architetturali, idiomi di libreria e convenzioni di progetto. La loro forza deriva dall'apprendimento su grandi corpora e dal post-training orientato a istruzioni, preferenze e sicurezza.

Da un punto di vista ingegneristico, e' essenziale ricordare che il modello non possiede accesso intrinseco alla realta' del repository. Le sue affermazioni diventano affidabili solo quando sono vincolate da osservazioni: lettura file, compilazione, test, documentazione ufficiale e output di strumenti. L'agente maturo e' quindi un sistema di verifica, non soltanto di generazione.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Context window, token e memoria

La context window definisce la quantita' massima di informazione che il modello puo' considerare in una singola interazione. Essa comprende istruzioni, cronologia, file, output dei tool e risposta generata. I token sono l'unita' computazionale di tale spazio; non coincidono perfettamente con parole o caratteri.

Il limite non e' solo quantitativo. Un contesto ampio ma rumoroso degrada la qualita' perche' aumenta competizione tra segnali rilevanti e irrilevanti. Il context engineering consiste nel selezionare, comprimere e ordinare informazione in modo che il modello riceva cio' che serve e non cio' che distrae.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Tool calling e function calling

Il tool calling e' il meccanismo con cui un modello richiede l'esecuzione di una funzione esterna secondo uno schema definito. La chiamata ha nome, parametri e spesso un contratto di output. Il modello non esegue direttamente la funzione: un runtime riceve la richiesta, applica policy e restituisce l'osservazione.

Questa separazione e' fondamentale per sicurezza e affidabilita'. La scelta del tool e' probabilistica e guidata dal contesto; l'esecuzione deve essere deterministica, autorizzata e registrata. In un ambiente professionale, un tool senza limiti equivale a dare al modello un'interfaccia di rischio non governata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. MCP (Model Context Protocol)

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Ragionamento iterativo e planning

RAG e indicizzazione permettono di recuperare informazione pertinente da documenti, codice, issue, PR e runbook. Per il codice, ricerca testuale, AST, language server e embeddings hanno proprieta' diverse: la ricerca simbolica e' precisa sui riferimenti, gli embeddings sono utili per similarita' semantica.

Il problema principale non e' soltanto recuperare informazione, ma recuperare informazione corretta, aggiornata e autorizzata. Metadata, versioning, filtri di accesso e ranking sono parte del sistema.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Agenti single-step vs multi-step

Il tema "Agenti single-step vs multi-step" va interpretato all'interno del capitolo "Fondamenti Tecnici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Sistemi multi-agent

I sistemi multi-agent distribuiscono lavoro tra ruoli. Il beneficio e' specializzazione; il costo e' coordinamento. Un orchestratore deve assegnare task, mantenere stato, risolvere conflitti e imporre criteri di stop.

La memoria condivisa deve essere sintetica e verificabile: obiettivi, decisioni, file modificati, blocchi e test. Senza struttura, piu' agenti generano rumore conversazionale invece di qualita'.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Prompt engineering per coding agent

Il tema "Prompt engineering per coding agent" va interpretato all'interno del capitolo "Fondamenti Tecnici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Dato un bug in un servizio Java, l'agente non puo' inferire con certezza la causa dal solo stack trace. Deve leggere codice, individuare test, eseguire una riproduzione, osservare il fallimento e aggiornare il piano. Questo illustra perche' il modello linguistico non basta: l'affidabilita' nasce dal collegamento tra generazione e strumenti verificabili.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Disegnare il ciclo perception-action-observation di un coding agent.
2. Scrivere un prompt che includa obiettivo, contesto, vincoli e criteri di accettazione.
3. Elencare tre casi in cui la context window puo' peggiorare invece che migliorare il risultato.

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
