# Capitolo 6 -- Context Engineering

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo approfondisce il context engineering come disciplina centrale dell'agentic software engineering. La qualita' di un agente dipende dalla qualita' del contesto: documentazione, istruzioni persistenti, esempi, RAG, indicizzazione e gestione dei token.

## Prerequisiti

- Conoscenza di repository software
- Esperienza con README e documentazione tecnica
- Nozioni base di ricerca testuale

## Risultati di apprendimento

- Progettare repository AI-ready
- Scrivere istruzioni persistenti efficaci
- Valutare RAG e indicizzazione del codice
- Ridurre allucinazioni tramite contesto verificabile

## Inquadramento teorico

Questo capitolo affronta **Context Engineering** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Perche il context engineering e piu importante del prompt

Il tema "Perche il context engineering e piu importante del prompt" va interpretato all'interno del capitolo "Context Engineering" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Come strutturare un repository per gli agenti

L'analisi del repository precede ogni modifica responsabile. Un agente deve identificare linguaggi, package manager, struttura dei moduli, test, CI, convenzioni, documentazione e dipendenze. Senza questa fase, il rischio e' applicare pattern generici a un sistema specifico.

La comprensione architetturale non richiede che l'agente 'veda tutto' simultaneamente. Richiede una rappresentazione utile: layer, flussi, contratti pubblici, dipendenze critiche e test di copertura. Il dependency graph consente di stimare impatto prima del diff.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. README efficaci

La documentazione persistente e' memoria istituzionale per umani e agenti. README, AGENTS.md, CLAUDE.md e istruzioni equivalenti devono specificare setup, comandi, convenzioni, policy, test e limiti di autonomia. Un file di istruzioni non aggiornato e' peggio di nessun file: produce sicurezza apparente.

La forma deve essere concreta. Frasi come 'scrivi codice pulito' sono inutili; indicazioni come 'usa constructor injection', 'non modificare schema DB senza approvazione', 'esegui mvn test -DskipITs per test veloci' orientano realmente il comportamento.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. AGENTS.md e CLAUDE.md

La documentazione persistente e' memoria istituzionale per umani e agenti. README, AGENTS.md, CLAUDE.md e istruzioni equivalenti devono specificare setup, comandi, convenzioni, policy, test e limiti di autonomia. Un file di istruzioni non aggiornato e' peggio di nessun file: produce sicurezza apparente.

La forma deve essere concreta. Frasi come 'scrivi codice pulito' sono inutili; indicazioni come 'usa constructor injection', 'non modificare schema DB senza approvazione', 'esegui mvn test -DskipITs per test veloci' orientano realmente il comportamento.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Prompt persistenti

La documentazione persistente e' memoria istituzionale per umani e agenti. README, AGENTS.md, CLAUDE.md e istruzioni equivalenti devono specificare setup, comandi, convenzioni, policy, test e limiti di autonomia. Un file di istruzioni non aggiornato e' peggio di nessun file: produce sicurezza apparente.

La forma deve essere concreta. Frasi come 'scrivi codice pulito' sono inutili; indicazioni come 'usa constructor injection', 'non modificare schema DB senza approvazione', 'esegui mvn test -DskipITs per test veloci' orientano realmente il comportamento.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Knowledge injection

RAG e indicizzazione permettono di recuperare informazione pertinente da documenti, codice, issue, PR e runbook. Per il codice, ricerca testuale, AST, language server e embeddings hanno proprieta' diverse: la ricerca simbolica e' precisa sui riferimenti, gli embeddings sono utili per similarita' semantica.

Il problema principale non e' soltanto recuperare informazione, ma recuperare informazione corretta, aggiornata e autorizzata. Metadata, versioning, filtri di accesso e ranking sono parte del sistema.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Retrieval Augmented Generation (RAG)

RAG e indicizzazione permettono di recuperare informazione pertinente da documenti, codice, issue, PR e runbook. Per il codice, ricerca testuale, AST, language server e embeddings hanno proprieta' diverse: la ricerca simbolica e' precisa sui riferimenti, gli embeddings sono utili per similarita' semantica.

Il problema principale non e' soltanto recuperare informazione, ma recuperare informazione corretta, aggiornata e autorizzata. Metadata, versioning, filtri di accesso e ranking sono parte del sistema.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Indicizzazione del codice

RAG e indicizzazione permettono di recuperare informazione pertinente da documenti, codice, issue, PR e runbook. Per il codice, ricerca testuale, AST, language server e embeddings hanno proprieta' diverse: la ricerca simbolica e' precisa sui riferimenti, gli embeddings sono utili per similarita' semantica.

Il problema principale non e' soltanto recuperare informazione, ma recuperare informazione corretta, aggiornata e autorizzata. Metadata, versioning, filtri di accesso e ranking sono parte del sistema.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Gestione dei token

La context window definisce la quantita' massima di informazione che il modello puo' considerare in una singola interazione. Essa comprende istruzioni, cronologia, file, output dei tool e risposta generata. I token sono l'unita' computazionale di tale spazio; non coincidono perfettamente con parole o caratteri.

Il limite non e' solo quantitativo. Un contesto ampio ma rumoroso degrada la qualita' perche' aumenta competizione tra segnali rilevanti e irrilevanti. Il context engineering consiste nel selezionare, comprimere e ordinare informazione in modo che il modello riceva cio' che serve e non cio' che distrae.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Tecniche anti-allucinazione

Nel DevOps, gli agenti aiutano a interpretare log, correggere pipeline, generare changelog, analizzare incident e proporre modifiche IaC. Tuttavia l'ambiente e' ad alto impatto: una modifica errata puo' consumare risorse, esporre dati o interrompere servizio.

La regola operativa e' gate progressivo. Lettura e analisi possono essere autonome; modifiche a pipeline richiedono PR; apply su infrastruttura e deploy produzione richiedono approvazione, rollback e osservabilita'.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Due team usano lo stesso modello sullo stesso task. Nel primo repository mancano test, README e convenzioni; nel secondo ci sono AGENTS.md, script standard e architettura documentata. Il secondo agente produce un risultato migliore non perche' il modello sia diverso, ma perche' il sistema informativo e' migliore.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Scrivere un AGENTS.md per un progetto Spring Boot.
2. Ridurre un prompt lungo in contesto persistente versionato.
3. Progettare un indice RAG per documentazione tecnica interna.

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
