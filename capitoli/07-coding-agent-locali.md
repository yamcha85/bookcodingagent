# Modulo 7 -- Coding Agent Locali

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Coding Agent Locali** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Obiettivi del modulo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Capire i concetti essenziali di Coding Agent Locali.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Modelli locali vs cloud

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Ollama

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


Ollama semplifica l'esecuzione locale di modelli. Il flusso tipico e': scaricare un coder model, avviare il runtime, collegarlo a Continue o a un agent custom e misurare qualita' sui propri task. Non valutare un modello locale su demo banali: testalo su bug e refactoring reali.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## GPU, VRAM e quantizzazione

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


VRAM e quantizzazione determinano esperienza locale. 8 GB bastano per modelli piccoli quantizzati; 12-16 GB migliorano l'usabilita'; 24 GB sono una soglia consumer molto interessante. Q4 risparmia memoria ma perde qualita'; Q5/Q6 spesso sono il compromesso migliore.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Qwen, DeepSeek, Llama e Mistral

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


Qwen, DeepSeek, Llama e Mistral rappresentano famiglie importanti per coding locale e ibrido. La scelta non va fatta per tifo: confronta licenza, dimensione, quantizzazione, performance su Java/TypeScript/Python, supporto tool calling e comportamento sui tuoi repository.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Setup locale completo

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Privacy e sicurezza

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prestazioni reali su hardware consumer

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Hybrid cloud/local architectures

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```


## Domande guida per NotebookLM

- Spiegami Modulo 7 -- Coding Agent Locali con esempi da sviluppatore backend enterprise.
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
