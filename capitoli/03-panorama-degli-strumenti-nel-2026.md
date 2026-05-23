# Modulo 3 -- Panorama degli Strumenti nel 2026

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Panorama degli Strumenti nel 2026** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Obiettivi del modulo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Capire i concetti essenziali di Panorama degli Strumenti nel 2026.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## OpenAI Codex

### Approfondimento operativo

OpenAI Codex va pensato come un collega digitale che lavora dentro un workspace controllato. Il punto non e' chiedergli solo "scrivi codice", ma assegnargli un task verificabile: leggere il repository, formulare un piano, modificare file, eseguire test e dichiarare cosa non ha potuto verificare. In pratica, Codex rende piu' economico trasformare issue, bug report e refactoring in diff concreti.

### Esempio professionale

Task buono: "Aggiungi validazione all'endpoint POST /customers, senza cambiare lo schema DB, usando lo stile gia' presente nei controller, con test MockMvc e riepilogo dei file modificati". Task debole: "migliora i customer". La differenza e' che il primo task offre contesto, vincoli e criteri di accettazione.

### Rischi da controllare

Permessi shell, accesso a file sensibili, uso di rete, installazione dipendenze, comandi distruttivi e overconfidence nella sintesi finale. La regola e' semplice: l'agente puo' accelerare, ma la prova resta nei test, nella build e nella review umana.


Codex e' il coding agent di OpenAI per lavorare su repository, modificare file, eseguire comandi e verificare risultati in un workspace agentico. Nel 2026 le comunicazioni ufficiali evidenziano app desktop, Windows, browser in-app, SSH/devbox, PR review, plugin e MCP. Usalo per task end-to-end, refactoring, test e migrazioni; resta prudente su permessi shell, costi e dati sensibili.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Anthropic Claude Code

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Claude Code e' un agente terminal-first di Anthropic. Vive nella CLI, legge codebase, pianifica feature, fa debug e si integra bene con pipeline Unix. Il file CLAUDE.md e' una memoria progettuale importante. E' forte su repository complessi, ma richiede policy chiare su comandi, filesystem e segreti.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## GitHub Copilot

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Copilot nel 2026 e' una piattaforma: autocomplete, chat, agent mode, cloud agent, CLI e code review. E' ideale per team gia' centrati su GitHub e VS Code. Va governato con attenzione: policy dati, costi, autorizzazioni repository e limiti della review automatica.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Microsoft Copilot Workspace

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

## Cursor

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

## Windsurf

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

## Google Gemini Code Assist

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


Gemini Code Assist offre agent mode in VS Code e IntelliJ, con contesto del progetto, tool integrati, supporto MCP e approvazione dei piani/tool. E' particolarmente naturale in ambienti Google Cloud. Alcune capacita' possono essere preview o soggette a disponibilita' e limiti enterprise.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Continue.dev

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

## Strumenti open source alternativi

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

## Confronto reale tra le piattaforme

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

- Spiegami Modulo 3 -- Panorama degli Strumenti nel 2026 con esempi da sviluppatore backend enterprise.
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
