# Modulo 2 -- Fondamenti Tecnici

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Fondamenti Tecnici** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Obiettivi del modulo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Capire i concetti essenziali di Fondamenti Tecnici.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Come funzionano i Large Language Model

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Un Large Language Model predice token sulla base del contesto. Nel codice, i token rappresentano parole, simboli, indentazione, identificatori e frammenti sintattici. Il modello non esegue codice internamente: produce ipotesi plausibili. La qualita' professionale arriva quando queste ipotesi vengono collegate a strumenti reali come compilatori, test, linter e runtime.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Context window, token e memoria

### Approfondimento operativo

Il context engineering e' il lavoro di progettare cio' che l'agente vede prima di agire. Un repository AI-ready riduce interpretazioni arbitrarie: README chiaro, istruzioni persistenti, documentazione architetturale, script test, esempi di stile e policy di sicurezza. Questo vale piu' di un prompt brillante scritto all'ultimo minuto.

### Esempio pratico

Un file AGENTS.md efficace dice: quali comandi usare, quali comandi evitare, come sono organizzati i layer, quali test eseguire, come gestire errori e quali modifiche richiedono approvazione. Se queste informazioni mancano, l'agente riempie i vuoti con pattern generici.

### Domanda chiave

Se un nuovo sviluppatore entrasse oggi nel repository, riuscirebbe a fare una modifica sicura in due ore? Se la risposta e' no, anche l'agente avra' problemi.


Il contesto e' il carburante dell'agente. Un prompt brillante su contesto sbagliato produce codice sbagliato. Devi progettare README, AGENTS.md, documentazione architetturale, script test, esempi e vincoli in modo che l'agente non debba indovinare.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Tool calling e function calling

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Tool calling e function calling permettono al modello di invocare funzioni esterne con parametri strutturati. Il modello decide che serve leggere un file o eseguire un test; il runtime esegue l'azione; l'output torna nel contesto. Questo trasforma il modello da generatore di testo a controller di un ambiente.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP (Model Context Protocol)

### Approfondimento operativo

MCP e' importante perche' separa l'agente dagli strumenti concreti. Invece di integrare ogni tool in modo proprietario, esponi capacita' tramite server MCP: filesystem limitato, database read-only, browser automation, issue tracker, documentazione interna o sistemi enterprise. L'agente scopre cosa puo' fare e invoca tool con input strutturato.

### Pattern architetturale

Host AI -> client MCP -> server MCP -> sistema esterno. Il server deve esporre descrizioni chiare, schemi stretti, output piccoli, timeout e log. Piu' il tool e' potente, piu' servono autorizzazioni e audit.

### Anti-pattern

Il peggior errore e' esporre un tool troppo generico, per esempio "esegui qualsiasi SQL" o "esegui qualsiasi comando shell". In enterprise, meglio tool piccoli e intenzionali: "cerca ordini read-only", "leggi stato pipeline", "recupera documentazione approvata".


MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Ragionamento iterativo e planning

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Il planning e' utile quando il task ha dipendenze, rischi o piu' file. Un buon piano e' breve, falsificabile e aggiornabile. Il loop sano e': analizza, pianifica, modifica poco, verifica, correggi. Se l'agente salta subito alla patch su un task ambiguo, va riportato alla fase di osservazione.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Agenti single-step vs multi-step

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Un agente single-step produce una risposta o patch in un colpo solo; e' adatto a snippet e spiegazioni. Un agente multi-step mantiene stato, usa tool ripetutamente e reagisce agli errori; e' necessario per bug fixing, refactoring, test generation, migrazioni e PR autonome.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Sistemi multi-agent

### Approfondimento operativo

I sistemi multi-agent non sono automaticamente piu' intelligenti. Sono utili quando il lavoro puo' essere diviso in ruoli: planner, implementer, tester, reviewer, security analyst e documentation writer. Il valore e' specializzazione e parallelismo; il costo e' coordinamento.

### Pattern sano

Un orchestratore assegna task piccoli, ogni agente produce output strutturato, un reviewer controlla coerenza e un test runner verifica. La memoria condivisa deve essere sintetica: stato, decisioni, file modificati, blocchi e rischi.

### Anti-pattern

Troppi agenti che discutono senza strumenti e senza criteri di stop. In produzione, meglio pochi agenti con ruoli chiari e verifiche forti.


Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prompt engineering per coding agent

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Per i coding agent il prompt efficace assomiglia a una mini-specifica: obiettivo, contesto, vincoli, criteri di accettazione, tool ammessi e verifica. Evita prompt vaghi come 'sistema questo codice'. Meglio: 'aggiungi rate limiting a POST /login usando Redis gia' presente, con test per limite superato e reset finestra'.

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

- Spiegami Modulo 2 -- Fondamenti Tecnici con esempi da sviluppatore backend enterprise.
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
