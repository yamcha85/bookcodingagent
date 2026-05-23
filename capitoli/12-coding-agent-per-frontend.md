# Modulo 12 -- Coding Agent per Frontend

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Coding Agent per Frontend** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Obiettivi del modulo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Capire i concetti essenziali di Coding Agent per Frontend.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## React e agenti

### Approfondimento operativo

Nel frontend gli agenti sono forti nel generare componenti, separare stato e view, scrivere test e correggere layout. Ma senza direzione visiva producono UI medie e intercambiabili. Specifica sempre design system, stati, breakpoint, accessibilita', performance e criteri visuali.

### Esempio pratico

Per React: "rifattorizza CheckoutForm separando hook di stato, validazione e rendering; mantieni API pubblica; aggiungi test per errore, submit e loading; verifica navigazione tastiera". Per Flutter: specifica SDK, state management e vincoli mobile.

### Verifica

Screenshot, test accessibilita', test componenti e controllo manuale dei flussi critici restano indispensabili.


Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Flutter e agenti

### Approfondimento operativo

Nel frontend gli agenti sono forti nel generare componenti, separare stato e view, scrivere test e correggere layout. Ma senza direzione visiva producono UI medie e intercambiabili. Specifica sempre design system, stati, breakpoint, accessibilita', performance e criteri visuali.

### Esempio pratico

Per React: "rifattorizza CheckoutForm separando hook di stato, validazione e rendering; mantieni API pubblica; aggiungi test per errore, submit e loading; verifica navigazione tastiera". Per Flutter: specifica SDK, state management e vincoli mobile.

### Verifica

Screenshot, test accessibilita', test componenti e controllo manuale dei flussi critici restano indispensabili.


Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Generazione UI

### Approfondimento operativo

Nel frontend gli agenti sono forti nel generare componenti, separare stato e view, scrivere test e correggere layout. Ma senza direzione visiva producono UI medie e intercambiabili. Specifica sempre design system, stati, breakpoint, accessibilita', performance e criteri visuali.

### Esempio pratico

Per React: "rifattorizza CheckoutForm separando hook di stato, validazione e rendering; mantieni API pubblica; aggiungi test per errore, submit e loading; verifica navigazione tastiera". Per Flutter: specifica SDK, state management e vincoli mobile.

### Verifica

Screenshot, test accessibilita', test componenti e controllo manuale dei flussi critici restano indispensabili.


Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Design system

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

## Testing frontend

### Approfondimento operativo

La qualita' di un workflow agentico dipende dalla verifica. Un agente puo' produrre codice plausibile ma sbagliato; test, linter, typecheck, scanner e review sono i giudici. Per bug fix seri, il pattern migliore e': test failing, fix minimo, test passing, controllo regressioni.

### Esempio pratico

Per una modifica Spring Boot: test unitario del service, test MockMvc del controller, verifica error handling, build Maven e controllo diff. Per frontend: unit test componenti, test accessibilita', screenshot desktop/mobile e controllo performance se la modifica tocca rendering o bundle.

### Segnale di maturita'

Una buona consegna agentica non dice solo "ho finito". Dice: file modificati, motivo, test eseguiti, test non eseguiti, rischi residui e prossimi controlli consigliati.


Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Refactoring componenti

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

## State management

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

## Performance optimization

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

## Accessibilita

### Approfondimento operativo

Nel frontend gli agenti sono forti nel generare componenti, separare stato e view, scrivere test e correggere layout. Ma senza direzione visiva producono UI medie e intercambiabili. Specifica sempre design system, stati, breakpoint, accessibilita', performance e criteri visuali.

### Esempio pratico

Per React: "rifattorizza CheckoutForm separando hook di stato, validazione e rendering; mantieni API pubblica; aggiungi test per errore, submit e loading; verifica navigazione tastiera". Per Flutter: specifica SDK, state management e vincoli mobile.

### Verifica

Screenshot, test accessibilita', test componenti e controllo manuale dei flussi critici restano indispensabili.


Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prompt visuali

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

- Spiegami Modulo 12 -- Coding Agent per Frontend con esempi da sviluppatore backend enterprise.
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
