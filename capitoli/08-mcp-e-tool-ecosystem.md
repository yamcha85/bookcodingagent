# Capitolo 8 -- MCP e Tool Ecosystem

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo studia il Model Context Protocol come infrastruttura di integrazione tra agenti e strumenti. Vengono analizzati host, client, server, discovery, transport, tool per database, filesystem e browser, con particolare attenzione alla sicurezza.

## Prerequisiti

- Conoscenza di API JSON
- Nozioni di client-server
- Esperienza con tool di sviluppo

## Risultati di apprendimento

- Descrivere l'architettura MCP
- Progettare server MCP custom
- Distinguere stdio e HTTP
- Applicare least privilege ai tool agentici

## Inquadramento teorico

Questo capitolo affronta **MCP e Tool Ecosystem** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Architettura MCP

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. MCP server

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. MCP client

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Tool discovery

Il tema "Tool discovery" va interpretato all'interno del capitolo "MCP e Tool Ecosystem" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. HTTP MCP vs STDIO MCP

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Creazione di un MCP server custom

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. MCP per database

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. MCP per filesystem

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. MCP per browser automation

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Sicurezza degli MCP tool

Il Model Context Protocol fornisce un modello client-host-server per collegare applicazioni AI a strumenti e fonti dati. Un host, per esempio un IDE o una CLI agentica, gestisce uno o piu' client; ciascun client comunica con un server MCP che espone tool, risorse e prompt. Il protocollo usa messaggi strutturati e consente discovery delle capacita'.

Il valore di MCP e' architetturale: riduce integrazioni ad hoc e rende i tool riusabili. Il rischio e' simmetrico: standardizzare l'accesso ai tool rende ancora piu' importante progettare confini di sicurezza, autenticazione, autorizzazione, output filtering e audit. MCP non rende sicuro un tool; rende esplicito il punto in cui la sicurezza va progettata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un server MCP per database espone solo query read-only predefinite con parametri validati, row limit e audit. L'agente puo' rispondere a domande operative senza mai ottenere accesso SQL arbitrario. La sicurezza deriva dalla forma del tool, non dalla buona volonta' del modello.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Disegnare un server MCP per documentazione interna.
2. Definire schema input/output per un tool read-only.
3. Elencare minacce di prompt injection legate agli output dei tool.

## Domande di autovalutazione

1. Quale parte del capitolo riguarda il modello linguistico e quale riguarda il sistema che lo circonda?
2. Quali decisioni devono rimanere sotto responsabilita' umana?
3. Quali metriche useresti per misurare se l'approccio proposto migliora davvero il processo software?
4. Quali rischi sarebbero accettabili in un progetto didattico ma non in produzione?

## Riferimenti essenziali

- [OpenAI Codex](https://openai.com/codex/)
- [OpenAI, Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/)
- [Anthropic, Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Model Context Protocol, Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol, Specification architecture](https://modelcontextprotocol.io/specification/2025-06-18/architecture)
