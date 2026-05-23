# Modulo 8 -- MCP e Tool Ecosystem

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **MCP e Tool Ecosystem** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Obiettivi del modulo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Capire i concetti essenziali di MCP e Tool Ecosystem.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Architettura MCP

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

## MCP server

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

## MCP client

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

## Tool discovery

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

## HTTP MCP vs STDIO MCP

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

## Creazione di un MCP server custom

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

## MCP per database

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

## MCP per filesystem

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

## MCP per browser automation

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

## Sicurezza degli MCP tool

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

- Spiegami Modulo 8 -- MCP e Tool Ecosystem con esempi da sviluppatore backend enterprise.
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
