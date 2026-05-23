# Capitolo 13 -- Testing, Qualita e Sicurezza

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo affronta il problema della qualita' del codice generato o modificato da agenti: test automatici, static analysis, security review, vulnerability detection, hallucination detection, benchmark, governance e auditabilita'.

## Prerequisiti

- Conoscenza di testing software
- Nozioni base di sicurezza applicativa
- Esperienza con CI o code review

## Risultati di apprendimento

- Costruire una strategia di verifica per agenti
- Distinguere test, scanner e review
- Riconoscere bug generati da AI
- Misurare qualita' e governance

## Inquadramento teorico

Questo capitolo affronta **Testing, Qualita e Sicurezza** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Test automatici

I test sono il principale meccanismo di trasformazione dell'output dell'agente in evidenza. Un agente puo' generare codice plausibile; i test stabiliscono se il comportamento richiesto e' preservato o raggiunto. La distinzione tra test unitari, integrazione, contract, end-to-end e smoke test rimane essenziale.

Nel lavoro con agenti, un buon report di verifica indica test aggiunti, test eseguiti, test non eseguiti e ragioni. L'assenza di questa informazione riduce la consegna a una proposta non certificata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Static analysis

Il tema "Static analysis" va interpretato all'interno del capitolo "Testing, Qualita e Sicurezza" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Security review

La sicurezza degli agenti e' una proprieta' di sistema. Non basta chiedere al modello di essere prudente: bisogna limitare tool, filtrare dati, mascherare segreti, loggare azioni, applicare RBAC e introdurre approvazioni. L'agente deve essere potente dentro il perimetro e impotente fuori.

Hallucination detection e auditabilita' sono complementari. La prima identifica affermazioni non fondate; la seconda permette di ricostruire cosa e' stato fatto, con quali input, modelli, tool e approvazioni. In enterprise, cio' e' requisito di governance.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Vulnerability detection

La sicurezza degli agenti e' una proprieta' di sistema. Non basta chiedere al modello di essere prudente: bisogna limitare tool, filtrare dati, mascherare segreti, loggare azioni, applicare RBAC e introdurre approvazioni. L'agente deve essere potente dentro il perimetro e impotente fuori.

Hallucination detection e auditabilita' sono complementari. La prima identifica affermazioni non fondate; la seconda permette di ricostruire cosa e' stato fatto, con quali input, modelli, tool e approvazioni. In enterprise, cio' e' requisito di governance.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Hallucination detection

La sicurezza degli agenti e' una proprieta' di sistema. Non basta chiedere al modello di essere prudente: bisogna limitare tool, filtrare dati, mascherare segreti, loggare azioni, applicare RBAC e introdurre approvazioni. L'agente deve essere potente dentro il perimetro e impotente fuori.

Hallucination detection e auditabilita' sono complementari. La prima identifica affermazioni non fondate; la seconda permette di ricostruire cosa e' stato fatto, con quali input, modelli, tool e approvazioni. In enterprise, cio' e' requisito di governance.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Controllo qualita del codice

Il tema "Controllo qualita del codice" va interpretato all'interno del capitolo "Testing, Qualita e Sicurezza" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. AI-generated bugs

Il bug fixing autonomo deve essere trattato come processo sperimentale. La sequenza raccomandata e': riproduzione, test failing, localizzazione causa, fix minimo, test passing e controllo regressioni. Saltare la riproduzione equivale a correggere una teoria non verificata.

Gli agenti sono efficaci nel leggere stack trace e cercare pattern, ma possono confondere correlazione e causalita'. Per questo il test di regressione e' parte costitutiva del fix, non accessorio.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Benchmarking agenti

Il tema "Benchmarking agenti" va interpretato all'interno del capitolo "Testing, Qualita e Sicurezza" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Governance enterprise

La sicurezza degli agenti e' una proprieta' di sistema. Non basta chiedere al modello di essere prudente: bisogna limitare tool, filtrare dati, mascherare segreti, loggare azioni, applicare RBAC e introdurre approvazioni. L'agente deve essere potente dentro il perimetro e impotente fuori.

Hallucination detection e auditabilita' sono complementari. La prima identifica affermazioni non fondate; la seconda permette di ricostruire cosa e' stato fatto, con quali input, modelli, tool e approvazioni. In enterprise, cio' e' requisito di governance.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Auditabilita

La sicurezza degli agenti e' una proprieta' di sistema. Non basta chiedere al modello di essere prudente: bisogna limitare tool, filtrare dati, mascherare segreti, loggare azioni, applicare RBAC e introdurre approvazioni. L'agente deve essere potente dentro il perimetro e impotente fuori.

Hallucination detection e auditabilita' sono complementari. La prima identifica affermazioni non fondate; la seconda permette di ricostruire cosa e' stato fatto, con quali input, modelli, tool e approvazioni. In enterprise, cio' e' requisito di governance.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un agente aggiunge retry a un pagamento, ma non garantisce idempotenza. I test unitari passano, ma una review di dominio individua rischio di doppio addebito. L'esempio mostra che test e AI review non sostituiscono comprensione del dominio.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Creare una checklist di review per codice generato da agenti.
2. Progettare benchmark interno su dieci bug reali.
3. Elencare controlli SAST/SCA/DAST per una pipeline agentica.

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
