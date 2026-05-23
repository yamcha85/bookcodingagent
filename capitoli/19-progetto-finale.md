# Capitolo 19 -- Progetto Finale

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il progetto finale richiede la progettazione di un coding agent enterprise completo per Java/Spring. Lo studente deve integrare IDE, MCP tools, database, Git, test, planning, modelli cloud/locali, workflow enterprise, dashboard e logging.

## Prerequisiti

- Completamento dei capitoli precedenti
- Esperienza con backend e Git
- Nozioni di sicurezza e CI/CD

## Risultati di apprendimento

- Progettare architettura completa
- Definire tool e policy
- Implementare workflow verificabile
- Produrre documentazione tecnica valutabile

## Inquadramento teorico

Questo capitolo affronta **Progetto Finale** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Realizzazione di un Coding Agent Enterprise Completo

Il tema "Realizzazione di un Coding Agent Enterprise Completo" va interpretato all'interno del capitolo "Progetto Finale" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. IDE integration

Il progetto finale deve essere valutato come sistema, non come demo. IDE integration, Git, MCP, database, test, modelli, dashboard e logging devono formare un'architettura coerente con confini di sicurezza espliciti.

Una consegna adeguata include diagrammi, policy, esempi di tool, test, log, criteri di valutazione e demo riproducibile. L'obiettivo non e' costruire l'agente piu' autonomo possibile, ma l'agente piu' affidabile per un contesto definito.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. MCP tools

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Database tools

L'accesso ai database e' una delle aree piu' rischiose per agenti. La generazione SQL puo' essere utile, ma deve essere separata dall'esecuzione mutante. In ambienti enterprise servono viste read-only, parametri validati, row limit, masking, timeout e audit.

Oracle introduce complessita' specifiche: piani di esecuzione, lock, transazioni, PL/SQL legacy, privilegi e impostazioni NLS. La review di query generate da AI deve includere correttezza logica e comportamento prestazionale su dati realistici.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Git integration

Il progetto finale deve essere valutato come sistema, non come demo. IDE integration, Git, MCP, database, test, modelli, dashboard e logging devono formare un'architettura coerente con confini di sicurezza espliciti.

Una consegna adeguata include diagrammi, policy, esempi di tool, test, log, criteri di valutazione e demo riproducibile. L'obiettivo non e' costruire l'agente piu' autonomo possibile, ma l'agente piu' affidabile per un contesto definito.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Testing automatico

I test sono il principale meccanismo di trasformazione dell'output dell'agente in evidenza. Un agente puo' generare codice plausibile; i test stabiliscono se il comportamento richiesto e' preservato o raggiunto. La distinzione tra test unitari, integrazione, contract, end-to-end e smoke test rimane essenziale.

Nel lavoro con agenti, un buon report di verifica indica test aggiunti, test eseguiti, test non eseguiti e ragioni. L'assenza di questa informazione riduce la consegna a una proposta non certificata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Planning multi-step

Il tema "Planning multi-step" va interpretato all'interno del capitolo "Progetto Finale" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Supporto Java/Spring

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Workflow enterprise

Workflow e agenti rispondono a problemi diversi. Un workflow deterministico e' preferibile quando il processo e' stabile e auditabile; un agente e' utile quando input e decisioni richiedono interpretazione. Strumenti come n8n e UiPath orchestrano integrazioni, mentre LangChain e LangGraph supportano composizione e controllo di flussi agentici.

LangGraph e' particolarmente rilevante perche' rappresenta lo stato e i passaggi come grafo controllabile. Questo riduce opacita' rispetto a loop autonomi non strutturati e facilita retry, fallback e human-in-the-loop.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Modelli cloud + locali

Il tema "Modelli cloud + locali" va interpretato all'interno del capitolo "Progetto Finale" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 11. Dashboard e logging

Il progetto finale deve essere valutato come sistema, non come demo. IDE integration, Git, MCP, database, test, modelli, dashboard e logging devono formare un'architettura coerente con confini di sicurezza espliciti.

Una consegna adeguata include diagrammi, policy, esempi di tool, test, log, criteri di valutazione e demo riproducibile. L'obiettivo non e' costruire l'agente piu' autonomo possibile, ma l'agente piu' affidabile per un contesto definito.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Il progetto simula una piattaforma interna per un'organizzazione regolata. L'agente deve supportare task Java/Spring, ma non puo' accedere liberamente a produzione, segreti o database mutanti. Il successo viene misurato da qualita', sicurezza, osservabilita' e usabilita'.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Consegnare diagramma architetturale.
2. Implementare almeno due tool MCP sicuri.
3. Scrivere documento di governance e piano di test.
4. Preparare demo con una modifica Java verificata.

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
