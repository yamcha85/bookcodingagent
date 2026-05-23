# Progetto Finale

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Progetto Finale** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Realizzazione di un Coding Agent Enterprise Completo

### Approfondimento operativo

In enterprise, il problema principale non e' se l'agente sa scrivere codice. Il problema e' se l'organizzazione puo' governare dati, permessi, costi, responsabilita' e audit. Servono policy per modelli approvati, dati vietati, repository ammessi, tool MCP, logging, retention e approvazioni.

### Scenario realistico

In banca, un agente non dovrebbe leggere liberamente file con PII, segreti o dati cliente. Dovrebbe passare da gateway, DLP, masking e tool read-only. Le azioni mutanti, come deploy, query database o merge, devono avere approvazione e tracciabilita'.

### Principio guida

Un agente enterprise deve essere potente per i task autorizzati e impotente fuori dal perimetro. La sicurezza migliore non e' chiedere al modello di comportarsi bene, ma progettare strumenti che rendano impossibile fare il danno sbagliato.


Costruisci un agente enterprise per repository Java/Spring con integrazione IDE, MCP tools, database read-only, Git integration, testing automatico, planning multi-step, supporto cloud+locale, dashboard e logging.

## IDE integration

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## MCP tools

### Approfondimento operativo

MCP e' importante perche' separa l'agente dagli strumenti concreti. Invece di integrare ogni tool in modo proprietario, esponi capacita' tramite server MCP: filesystem limitato, database read-only, browser automation, issue tracker, documentazione interna o sistemi enterprise. L'agente scopre cosa puo' fare e invoca tool con input strutturato.

### Pattern architetturale

Host AI -> client MCP -> server MCP -> sistema esterno. Il server deve esporre descrizioni chiare, schemi stretti, output piccoli, timeout e log. Piu' il tool e' potente, piu' servono autorizzazioni e audit.

### Anti-pattern

Il peggior errore e' esporre un tool troppo generico, per esempio "esegui qualsiasi SQL" o "esegui qualsiasi comando shell". In enterprise, meglio tool piccoli e intenzionali: "cerca ordini read-only", "leggi stato pipeline", "recupera documentazione approvata".


MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

## Database tools

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Git integration

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Testing automatico

### Approfondimento operativo

La qualita' di un workflow agentico dipende dalla verifica. Un agente puo' produrre codice plausibile ma sbagliato; test, linter, typecheck, scanner e review sono i giudici. Per bug fix seri, il pattern migliore e': test failing, fix minimo, test passing, controllo regressioni.

### Esempio pratico

Per una modifica Spring Boot: test unitario del service, test MockMvc del controller, verifica error handling, build Maven e controllo diff. Per frontend: unit test componenti, test accessibilita', screenshot desktop/mobile e controllo performance se la modifica tocca rendering o bundle.

### Segnale di maturita'

Una buona consegna agentica non dice solo "ho finito". Dice: file modificati, motivo, test eseguiti, test non eseguiti, rischi residui e prossimi controlli consigliati.


Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

## Planning multi-step

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Supporto Java/Spring

### Approfondimento operativo

Nel backend enterprise gli agenti sono utilissimi per lavori strutturati: endpoint REST, DTO, validation, test, refactoring legacy, migrazione API e documentazione. Il successo dipende dalla chiarezza dei layer: controller, service, repository, client esterni, eventi e database.

### Esempio pratico

Prompt efficace: "Aggiungi GET /orders/{id}, non esporre entity JPA, usa DTO, gestisci 404 con error handler esistente, aggiungi test service e MockMvc, esegui mvn test mirato". Questo riduce al minimo invenzioni e cambi non richiesti.

### Rischio tipico

Gli agenti tendono a generare codice che compila in astratto ma non rispetta convenzioni aziendali. Per questo servono esempi nel repository, test esistenti e istruzioni persistenti.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Workflow enterprise

### Approfondimento operativo

In enterprise, il problema principale non e' se l'agente sa scrivere codice. Il problema e' se l'organizzazione puo' governare dati, permessi, costi, responsabilita' e audit. Servono policy per modelli approvati, dati vietati, repository ammessi, tool MCP, logging, retention e approvazioni.

### Scenario realistico

In banca, un agente non dovrebbe leggere liberamente file con PII, segreti o dati cliente. Dovrebbe passare da gateway, DLP, masking e tool read-only. Le azioni mutanti, come deploy, query database o merge, devono avere approvazione e tracciabilita'.

### Principio guida

Un agente enterprise deve essere potente per i task autorizzati e impotente fuori dal perimetro. La sicurezza migliore non e' chiedere al modello di comportarsi bene, ma progettare strumenti che rendano impossibile fare il danno sbagliato.


In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

## Modelli cloud + locali

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Dashboard e logging

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.


## Domande guida per NotebookLM

- Spiegami Progetto Finale con esempi da sviluppatore backend enterprise.
- Quali concetti devo padroneggiare prima di passare al capitolo successivo?
- Crea 10 flashcard con domanda e risposta.
- Genera 5 domande da colloquio su questo capitolo, con risposta ideale.
- Trasforma le checklist in un piano di studio di 7 giorni.
- Quali rischi pratici dovrei ricordare in un contesto aziendale?

## Mini-lab di consolidamento

Scegli un repository piccolo o un progetto demo. Scrivi un task agentico usando questo formato:

```text
Obiettivo: ...
Contesto disponibile: ...
Vincoli tecnici: ...
Tool ammessi: ...
Criteri di accettazione: ...
Verifica obbligatoria: ...
Rischi da dichiarare: ...
```

Poi chiedi a NotebookLM di valutare se il task e' abbastanza chiaro per un coding agent.
