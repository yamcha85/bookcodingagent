# Appendici

## Come usare questo capitolo con NotebookLM

Questo file e' progettato per essere caricato singolarmente in NotebookLM. Contiene contesto, spiegazioni, esempi, checklist e domande guida. Dopo il caricamento puoi chiedere a NotebookLM di:

- spiegarti il capitolo come se fossi uno sviluppatore esperto ma nuovo al mondo AI;
- creare una mappa concettuale dei concetti chiave;
- generare quiz, flashcard e domande di colloquio;
- trasformare le checklist in un piano operativo per il tuo team;
- confrontare gli strumenti o le architetture citate;
- proporre esercizi pratici basati sul tuo stack reale.

## Sintesi esecutiva

Questo capitolo approfondisce **Appendici** con un taglio pratico. L'obiettivo non e' memorizzare definizioni, ma costruire un modello mentale utilizzabile: quando usare un coding agent, quali limiti aspettarsi, come preparare contesto e strumenti, come verificare il risultato e come portare queste pratiche in ambienti professionali.


## Glossario completo

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Agent: sistema AI che puo' usare strumenti e iterare verso un obiettivo.
- AI assistant: interfaccia conversazionale basata su modello.
- Context window: limite di token considerati dal modello in una sessione.
- Embedding: rappresentazione vettoriale di testo o codice.
- Function calling: invocazione strutturata di funzioni esterne.
- MCP: protocollo per collegare agenti a tool, dati e sistemi.
- RAG: recupero di informazioni da indice per arricchire il contesto.
- Sandbox: ambiente isolato per eseguire codice o comandi.
- Prompt injection: tentativo di manipolare il modello tramite input malevolo.
- Tool poisoning: manipolazione di descrizioni o output di tool per guidare azioni sbagliate.

## Architetture di riferimento

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


```text
Developer: IDE/CLI -> coding agent -> filesystem -> test runner -> Git -> modello cloud/locale
Enterprise: IDE/CLI -> AI gateway -> policy engine -> model router -> MCP gateway -> audit log
Multi-agent: Supervisor -> Planner -> Implementer -> Tester -> Security reviewer -> Documentation agent
```

## Checklist repository AI-ready

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- README aggiornato.
- AGENTS.md, CLAUDE.md o istruzioni equivalenti.
- Script test, lint e format standard.
- Setup locale riproducibile.
- Architettura e decisioni documentate.
- Policy su segreti e comandi vietati.
- CI funzionante e test veloci.

## Hardware consigliato

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


- Minimo locale: 16 GB RAM, SSD, modello piccolo quantizzato.
- Buono consumer: 32-64 GB RAM, GPU 12-24 GB VRAM.
- Enterprise: GPU server, model serving, monitoring, isolamento tenant e team MLOps.

## Costi reali cloud vs locale

### Approfondimento operativo

I modelli locali sono attraenti per privacy e controllo, ma non sono automaticamente migliori. La loro utilita' dipende da modello, quantizzazione, VRAM, tool calling, dimensione del repository e complessita' del task. Spesso la soluzione migliore e' ibrida: locale per completamento e dati sensibili, cloud per reasoning difficile.

### Benchmark personale

Crea un set di prove con bug reali, refactoring, test generation e spiegazioni di architettura. Misura successo, tempo, costo, qualita' del diff e numero di interventi umani. Non scegliere un modello da classifiche generiche: scegli su workload reale.

### Regola pratica

Se il task richiede comprensione profonda di piu' file e planning lungo, il cloud tende ancora a vincere. Se il task e' locale, ripetitivo e sensibile, il modello locale puo' essere perfetto.


Il costo totale include licenze, token, richieste premium, minuti CI, hardware, energia, manutenzione, tempo umano e rischio. Il cloud vince spesso su qualita' e velocita'; il locale vince su controllo e privacy per task mirati.

## Prompt template professionali

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Criteri di accettazione: ...
Tool ammessi: ...
Verifica: ...
Output: piano, file modificati, test eseguiti, rischi residui.
```

## Configurazioni enterprise esempio

### Approfondimento operativo

In enterprise, il problema principale non e' se l'agente sa scrivere codice. Il problema e' se l'organizzazione puo' governare dati, permessi, costi, responsabilita' e audit. Servono policy per modelli approvati, dati vietati, repository ammessi, tool MCP, logging, retention e approvazioni.

### Scenario realistico

In banca, un agente non dovrebbe leggere liberamente file con PII, segreti o dati cliente. Dovrebbe passare da gateway, DLP, masking e tool read-only. Le azioni mutanti, come deploy, query database o merge, devono avere approvazione e tracciabilita'.

### Principio guida

Un agente enterprise deve essere potente per i task autorizzati e impotente fuori dal perimetro. La sicurezza migliore non e' chiedere al modello di comportarsi bene, ma progettare strumenti che rendano impossibile fare il danno sbagliato.


```yaml
permissions:
  filesystem:
    read: true
    write_workspace: true
    write_outside_workspace: false
  shell:
    allow: [rg, git diff, mvn test, npm test]
    require_approval: [npm install, docker compose up, mvn deploy]
    deny: [rm -rf, git reset --hard, kubectl delete]
  database:
    default: read_only
    max_rows: 1000
    mask_pii: true
```

## Roadmap professionale per diventare AI Engineer/Agent Engineer

### Approfondimento operativo

Questo argomento va letto come una competenza di progettazione del lavoro. Un coding agent produce valore quando riceve un obiettivo chiaro, contesto sufficiente, strumenti sicuri e criteri di verifica. Se manca uno di questi elementi, l'agente puo' sembrare produttivo ma generare debito tecnico.

### Esempio pratico

Trasforma sempre richieste vaghe in task operativi. Invece di "sistema questa parte", formula: cosa deve cambiare, cosa non deve cambiare, quali file o layer sono coinvolti, quali test devono passare e quale output finale vuoi ricevere.

### Errori comuni

Delegare troppo presto, non leggere il diff, non eseguire test, ignorare i limiti del contesto, dare accesso a tool troppo potenti e confondere una risposta fluida con una risposta verificata.


1. Consolida software engineering: Git, test, API, database, CI/CD, sicurezza.
2. Impara fondamenti AI pratici: token, context, embeddings, RAG, tool calling.
3. Diventa power user di Codex, Claude Code, Copilot, Cursor o equivalenti.
4. Progetta repository AI-ready con istruzioni persistenti e test affidabili.
5. Crea MCP server sicuri e tool interni con least privilege.
6. Studia governance enterprise: DLP, audit, RBAC, cost control, compliance.
7. Misura risultati: tempo, difetti, costo, review findings, developer experience.

# Conclusione

Diventare esperto di coding agent non significa conoscere l'ultimo nome di modello. Significa saper progettare contesto, strumenti, vincoli e verifiche. Il valore umano si sposta su obiettivi corretti, architettura, sicurezza, review e responsabilita'. Questa e' la disciplina dell'agentic software engineering.


## Domande guida per NotebookLM

- Spiegami Appendici con esempi da sviluppatore backend enterprise.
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
