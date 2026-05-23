# Capitolo 20 -- Appendici

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Le appendici raccolgono strumenti di consultazione: glossario, architetture di riferimento, checklist, hardware, costi, template di prompt, configurazioni enterprise e roadmap professionale.

## Prerequisiti

- Lettura selettiva dei capitoli precedenti

## Risultati di apprendimento

- Usare checklist operative
- Consultare glossario e architetture
- Adattare template a contesti reali
- Pianificare una roadmap professionale

## Inquadramento teorico

Questo capitolo affronta **Appendici** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Glossario completo

Il tema "Glossario completo" va interpretato all'interno del capitolo "Appendici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Architetture di riferimento

Il tema "Architetture di riferimento" va interpretato all'interno del capitolo "Appendici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Checklist repository AI-ready

L'analisi del repository precede ogni modifica responsabile. Un agente deve identificare linguaggi, package manager, struttura dei moduli, test, CI, convenzioni, documentazione e dipendenze. Senza questa fase, il rischio e' applicare pattern generici a un sistema specifico.

La comprensione architetturale non richiede che l'agente 'veda tutto' simultaneamente. Richiede una rappresentazione utile: layer, flussi, contratti pubblici, dipendenze critiche e test di copertura. Il dependency graph consente di stimare impatto prima del diff.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Hardware consigliato

Il costo degli agenti comprende licenze, token, richieste premium, minuti CI, storage, GPU, energia, manutenzione e tempo umano. Una valutazione seria include anche rischio: un agente economico che genera difetti costosi e' in realta' caro.

Hardware locale e cloud non sono alternative assolute. Il cloud offre capacita' e manutenzione ridotta; il locale offre controllo e costo marginale prevedibile. La scelta dipende da carico, dati, competenze e vincoli organizzativi.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Costi reali cloud vs locale

I modelli locali offrono controllo e privacy, ma introducono vincoli hardware e qualitativi. Ollama e strumenti analoghi semplificano download, esecuzione e integrazione, ma non eliminano la necessita' di benchmarking sul proprio codice.

VRAM, quantizzazione e dimensione del modello determinano latenza e qualita'. Una scelta responsabile valuta task reali: completamento, spiegazione, refactoring, test generation e debugging multi-file. L'architettura ibrida resta spesso la soluzione piu' equilibrata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Prompt template professionali

Il tema "Prompt template professionali" va interpretato all'interno del capitolo "Appendici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Configurazioni enterprise esempio

Il tema "Configurazioni enterprise esempio" va interpretato all'interno del capitolo "Appendici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Roadmap professionale per diventare AI Engineer/Agent Engineer

Il tema "Roadmap professionale per diventare AI Engineer/Agent Engineer" va interpretato all'interno del capitolo "Appendici" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un team che adotta agenti usa le appendici come base per standard interni: checklist repository, template AGENTS.md, policy tool e matrice costi. Le appendici non sono materiale secondario: sono strumenti di trasferimento dalla teoria alla pratica.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Personalizzare la checklist per un proprio repository.
2. Stimare costo cloud/local per un team di dieci persone.
3. Scrivere roadmap personale a sei mesi.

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
