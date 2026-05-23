# Capitolo 3 -- Panorama degli Strumenti nel 2026

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo analizza le principali piattaforme per agentic software engineering disponibili nel 2026. L'analisi non si limita a elencare prodotti, ma propone criteri comparativi: grado di autonomia, integrazione con IDE e Git, supporto MCP, governance, modelli disponibili e idoneita' enterprise.

## Prerequisiti

- Conoscenza del workflow Git
- Esperienza con almeno un IDE moderno
- Comprensione generale di servizi cloud e SaaS

## Risultati di apprendimento

- Confrontare Codex, Claude Code, Copilot, Cursor, Windsurf, Gemini Code Assist e Continue
- Scegliere strumenti in base al contesto organizzativo
- Separare feature di prodotto da principi stabili
- Valutare trade-off tra tool proprietari e open source

## Inquadramento teorico

Questo capitolo affronta **Panorama degli Strumenti nel 2026** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. OpenAI Codex

OpenAI Codex rappresenta una classe di agenti orientati a task di sviluppo end-to-end. La documentazione e le comunicazioni ufficiali del 2026 descrivono un'esperienza capace di lavorare su repository, gestire file, usare terminali, integrare ambienti di sviluppo e sostenere flussi di verifica. Il punto rilevante non e' solo la generazione di codice, ma la capacita' di operare in un workspace.

In ambito universitario Codex e' un caso di studio utile per comprendere il passaggio da assistant a agente. L'interazione non e' piu' domanda-risposta, ma assegnazione di un compito con vincoli e prove. La valutazione deve includere qualita' del piano, minimalita' del diff, correttezza dei test, gestione delle incertezze e rispetto delle policy dell'ambiente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Anthropic Claude Code

Claude Code e' un esempio importante di agente terminal-first. Il terminale non e' un dettaglio di interfaccia: permette composizione con strumenti Unix, script, pipeline, test runner e workflow CI. Questo orientamento favorisce sviluppatori che ragionano in termini di comandi riproducibili e ambienti testuali.

Il vantaggio didattico di Claude Code e' mostrare che un agente puo' essere integrato nel flusso quotidiano senza sostituire l'ambiente. Il rischio, tuttavia, e' proporzionale alla potenza della shell. Serve una tassonomia dei comandi: lettura, build, test, installazione, rete, modifica dati, operazioni distruttive.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. GitHub Copilot

GitHub Copilot nel 2026 include funzionalita' che vanno oltre l'autocomplete: agent mode negli IDE, coding agent su GitHub, review, CLI e integrazione con pull request. La documentazione GitHub distingue l'agente che opera in ambiente GitHub Actions e apre PR dal mode agentico locale nell'IDE.

Questo rende Copilot particolarmente interessante per analizzare la dimensione collaborativa. Un agente che lavora su issue e PR lascia tracce: branch, commit, log, review request. La trasparenza e' superiore a molte sessioni locali non documentate, ma resta necessario un umano responsabile del merge e della correttezza di dominio.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Microsoft Copilot Workspace

Il tema "Microsoft Copilot Workspace" va interpretato all'interno del capitolo "Panorama degli Strumenti nel 2026" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Cursor

Cursor e' un IDE AI-first che incorpora completamento, chat, agenti, regole di progetto e integrazione con contesto di codebase. La sua importanza sta nell'aver reso l'interazione agentica parte dell'editing quotidiano, non un servizio separato. Regole, contesto e tool sono elementi centrali.

Dal punto di vista metodologico, Cursor mostra il ruolo dell'esperienza utente: un agente utile deve essere vicino al codice, al diff e ai feedback del developer. Tuttavia, il lock-in e la portabilita' delle regole devono essere valutati in ambienti professionali.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Windsurf

Windsurf, con Cascade, rappresenta un altro approccio IDE agentico: modalita' chat/code, tool calling, consapevolezza del contesto, checkpoint e integrazione con linter. Questi elementi riducono attrito tra intenzione, modifica e verifica.

La nozione di checkpoint e' didatticamente rilevante: un agente efficace deve permettere ritorno indietro, confronto e revisione. L'autonomia senza reversibilita' e' inaccettabile in progetti complessi.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Google Gemini Code Assist

Gemini Code Assist e' rilevante soprattutto per organizzazioni integrate con Google Cloud. La documentazione descrive assistenza in IDE supportati, funzionalita' enterprise, personalizzazione su repository privati e agent mode con tool e MCP. Alcune funzioni possono essere soggette a stato preview o condizioni specifiche.

Il caso Gemini mostra come i coding agent entrino nel ciclo build-deploy-operate, non solo nella scrittura del codice. Per questo la valutazione deve includere IAM, integrazione cloud, data handling e citazioni o tracciabilita' delle fonti quando disponibili.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Continue.dev

Continue.dev e' importante come soluzione configurabile e open source per IDE, terminale e pipeline. Permette di scegliere modelli, definire assistenti, collegare tool e sperimentare architetture locali o ibride.

Il suo valore didattico e' mostrare che l'agentic coding non coincide con un vendor. Un'organizzazione puo' costruire il proprio stack, ma paga complessita' di configurazione, manutenzione, osservabilita' e valutazione dei modelli.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Strumenti open source alternativi

L'ecosistema open source fornisce laboratorio di idee, trasparenza e possibilita' di personalizzazione. OpenHands/OpenDevin, AutoGen, CrewAI e Semantic Kernel incarnano approcci diversi: ambienti software engineering completi, conversazioni multi-agent, ruoli/task e integrazione enterprise.

L'adozione open source deve considerare maturita', sicurezza, manutenzione, licenza e osservabilita'. Il vantaggio non e' solo costo, ma capacita' di comprendere e modificare il sistema.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Confronto reale tra le piattaforme

Il tema "Confronto reale tra le piattaforme" va interpretato all'interno del capitolo "Panorama degli Strumenti nel 2026" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Una software house usa GitHub Enterprise, VS Code e microservizi Java. Copilot coding agent si integra bene con issue e PR; Claude Code e' utile per lavoro terminal-first; Codex puo' gestire task workspace complessi; Continue permette sperimentazione con modelli locali. La scelta corretta non e' un singolo vincitore, ma una matrice di uso.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Costruire una tabella di valutazione con dieci criteri e pesi.
2. Scegliere due strumenti per un team bancario e motivare la scelta.
3. Distinguere funzioni indispensabili da funzioni nice-to-have in un IDE agentico.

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
- [Google Cloud, Gemini Code Assist overview](https://docs.cloud.google.com/gemini/docs/codeassist/overview)
- [Continue documentation](https://docs.continue.dev/index)
- [Cursor documentation, Concepts](https://docs.cursor.com/get-started/concepts)
- [Windsurf documentation, Cascade](https://docs.windsurf.com/windsurf/cascade/cascade)
- [Ollama documentation](https://docs.ollama.com/)
