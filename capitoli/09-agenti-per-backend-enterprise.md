# Capitolo 9 -- Agenti per Backend Enterprise

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo applica i coding agent al backend enterprise: Spring Boot, Java legacy, API REST, gRPC, Oracle, SQL review, microservizi, architetture event-driven e testing. L'enfasi e' su affidabilita', convenzioni e controllo del rischio.

## Prerequisiti

- Java e Spring Boot
- Nozioni di SQL
- Conoscenza di architetture enterprise

## Risultati di apprendimento

- Guidare agenti su progetti Spring Boot
- Modernizzare codice legacy in modo incrementale
- Valutare SQL generato da AI
- Progettare test enterprise adeguati

## Inquadramento teorico

Questo capitolo affronta **Agenti per Backend Enterprise** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Spring Boot + coding agent

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Java enterprise modernization

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Refactoring legacy

Il refactoring agentico deve rispettare la definizione classica: miglioramento della struttura interna senza modifica del comportamento osservabile. L'agente e' utile per operazioni ripetitive, ma deve essere vincolato da test, diff piccoli e criteri espliciti.

Un errore frequente e' chiedere un miglioramento architetturale vago. La formulazione corretta specifica oggetto, invarianti, scope, test e strategia di rollback. La qualita' del refactoring dipende piu' dalla specifica che dalla creativita' dell'agente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Generazione API REST

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. gRPC e agenti

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Oracle integration

L'accesso ai database e' una delle aree piu' rischiose per agenti. La generazione SQL puo' essere utile, ma deve essere separata dall'esecuzione mutante. In ambienti enterprise servono viste read-only, parametri validati, row limit, masking, timeout e audit.

Oracle introduce complessita' specifiche: piani di esecuzione, lock, transazioni, PL/SQL legacy, privilegi e impostazioni NLS. La review di query generate da AI deve includere correttezza logica e comportamento prestazionale su dati realistici.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. SQL generation e review

L'accesso ai database e' una delle aree piu' rischiose per agenti. La generazione SQL puo' essere utile, ma deve essere separata dall'esecuzione mutante. In ambienti enterprise servono viste read-only, parametri validati, row limit, masking, timeout e audit.

Oracle introduce complessita' specifiche: piani di esecuzione, lock, transazioni, PL/SQL legacy, privilegi e impostazioni NLS. La review di query generate da AI deve includere correttezza logica e comportamento prestazionale su dati realistici.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Microservizi

Microservizi ed event-driven architecture amplificano i rischi dell'automazione. Un agente puo' creare rapidamente un servizio, ma non puo' decidere da solo confini di dominio, proprieta' dei dati, transazioni distribuite e osservabilita'.

Negli eventi occorrono schema versionato, idempotenza, retry, dead letter queue, correlation id e contract test. Senza questi elementi, il codice generato produce sistemi fragili anche se compila.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Event-driven architecture

Microservizi ed event-driven architecture amplificano i rischi dell'automazione. Un agente puo' creare rapidamente un servizio, ma non puo' decidere da solo confini di dominio, proprieta' dei dati, transazioni distribuite e osservabilita'.

Negli eventi occorrono schema versionato, idempotenza, retry, dead letter queue, correlation id e contract test. Senza questi elementi, il codice generato produce sistemi fragili anche se compila.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Testing enterprise

I test sono il principale meccanismo di trasformazione dell'output dell'agente in evidenza. Un agente puo' generare codice plausibile; i test stabiliscono se il comportamento richiesto e' preservato o raggiunto. La distinzione tra test unitari, integrazione, contract, end-to-end e smoke test rimane essenziale.

Nel lavoro con agenti, un buon report di verifica indica test aggiunti, test eseguiti, test non eseguiti e ragioni. L'assenza di questa informazione riduce la consegna a una proposta non certificata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un monolite Java 8 viene portato a Java 21. L'agente identifica API deprecate, aggiorna plugin Maven, genera test di regressione e propone refactoring. La migrazione resta incrementale: ogni passo produce compilazione, test e review.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Scrivere un prompt per generare endpoint REST senza esporre entity JPA.
2. Revisionare una query SQL generata da AI.
3. Progettare test contract per un evento asincrono.

## Domande di autovalutazione

1. Quale parte del capitolo riguarda il modello linguistico e quale riguarda il sistema che lo circonda?
2. Quali decisioni devono rimanere sotto responsabilita' umana?
3. Quali metriche useresti per misurare se l'approccio proposto migliora davvero il processo software?
4. Quali rischi sarebbero accettabili in un progetto didattico ma non in produzione?

## Riferimenti essenziali

- [OpenAI Codex](https://openai.com/codex/)
- [OpenAI, Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/)
- [GitHub Docs, About GitHub Copilot coding agent](https://docs.github.com/en/copilot/concepts/coding-agent/coding-agent)
- [Model Context Protocol, Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol, Specification architecture](https://modelcontextprotocol.io/specification/2025-06-18/architecture)
- [Google Cloud, Gemini Code Assist overview](https://docs.cloud.google.com/gemini/docs/codeassist/overview)
