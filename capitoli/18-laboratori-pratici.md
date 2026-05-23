# Laboratori Pratici

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Laboratori Pratici** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Lab 1 -- Primo coding agent locale

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


Crea un repository demo, chiedi una feature piccola, fai eseguire i test e revisiona il diff.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 2 -- Setup Ollama + VS Code

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


Installa Ollama, scarica un modello coder, collega Continue o un'estensione compatibile e testa su file singolo.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 3 -- Creazione MCP server

### Approfondimento operativo

MCP e' importante perche' separa l'agente dagli strumenti concreti. Invece di integrare ogni tool in modo proprietario, esponi capacita' tramite server MCP: filesystem limitato, database read-only, browser automation, issue tracker, documentazione interna o sistemi enterprise. L'agente scopre cosa puo' fare e invoca tool con input strutturato.

### Pattern architetturale

Host AI -> client MCP -> server MCP -> sistema esterno. Il server deve esporre descrizioni chiare, schemi stretti, output piccoli, timeout e log. Piu' il tool e' potente, piu' servono autorizzazioni e audit.

### Anti-pattern

Il peggior errore e' esporre un tool troppo generico, per esempio "esegui qualsiasi SQL" o "esegui qualsiasi comando shell". In enterprise, meglio tool piccoli e intenzionali: "cerca ordini read-only", "leggi stato pipeline", "recupera documentazione approvata".


Crea un server MCP read-only con tool list_projects, get_project_status e search_docs.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 4 -- Agent che modifica codice Java

### Approfondimento operativo

Nel backend enterprise gli agenti sono utilissimi per lavori strutturati: endpoint REST, DTO, validation, test, refactoring legacy, migrazione API e documentazione. Il successo dipende dalla chiarezza dei layer: controller, service, repository, client esterni, eventi e database.

### Esempio pratico

Prompt efficace: "Aggiungi GET /orders/{id}, non esporre entity JPA, usa DTO, gestisci 404 con error handler esistente, aggiungi test service e MockMvc, esegui mvn test mirato". Questo riduce al minimo invenzioni e cambi non richiesti.

### Rischio tipico

Gli agenti tendono a generare codice che compila in astratto ma non rispetta convenzioni aziendali. Per questo servono esempi nel repository, test esistenti e istruzioni persistenti.


Aggiungi validazione a un endpoint Spring Boot con DTO, error handler e test MockMvc.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 5 -- Agent che usa Oracle

### Approfondimento operativo

Nel backend enterprise gli agenti sono utilissimi per lavori strutturati: endpoint REST, DTO, validation, test, refactoring legacy, migrazione API e documentazione. Il successo dipende dalla chiarezza dei layer: controller, service, repository, client esterni, eventi e database.

### Esempio pratico

Prompt efficace: "Aggiungi GET /orders/{id}, non esporre entity JPA, usa DTO, gestisci 404 con error handler esistente, aggiungi test service e MockMvc, esegui mvn test mirato". Questo riduce al minimo invenzioni e cambi non richiesti.

### Rischio tipico

Gli agenti tendono a generare codice che compila in astratto ma non rispetta convenzioni aziendali. Per questo servono esempi nel repository, test esistenti e istruzioni persistenti.


Progetta un tool read-only con bind variables, row limit, masking PII, timeout e audit.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 6 -- Agent + n8n

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Crea workflow issue triage: nuova issue, classificazione AI, label, assegnazione, commento riepilogo.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 7 -- Agent multi-tool

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Combina GitHub, filesystem e test runner per leggere issue, modificare codice e preparare PR summary.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 8 -- Agent che testa automaticamente

### Approfondimento operativo

La qualita' di un workflow agentico dipende dalla verifica. Un agente puo' produrre codice plausibile ma sbagliato; test, linter, typecheck, scanner e review sono i giudici. Per bug fix seri, il pattern migliore e': test failing, fix minimo, test passing, controllo regressioni.

### Esempio pratico

Per una modifica Spring Boot: test unitario del service, test MockMvc del controller, verifica error handling, build Maven e controllo diff. Per frontend: unit test componenti, test accessibilita', screenshot desktop/mobile e controllo performance se la modifica tocca rendering o bundle.

### Segnale di maturita'

Una buona consegna agentica non dice solo "ho finito". Dice: file modificati, motivo, test eseguiti, test non eseguiti, rischi residui e prossimi controlli consigliati.


Da un bug report genera test failing, implementa fix minimo ed esegui test mirati.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 9 -- Refactoring di codice legacy

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Usa golden master test, diff piccoli e review umana per refactoring incrementale.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 10 -- Costruzione di un mini Claude Code open source

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Costruisci una CLI con loop REPL, read/write file con conferma, shell allowlist, modello locale/API e log sessione.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.


## Domande guida per NotebookLM

- Spiegami Laboratori Pratici con esempi da sviluppatore backend enterprise.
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
