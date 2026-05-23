# Corso Completo sui Coding Agent (2026)

**Versione:** 2026-05-23
**Pubblico:** sviluppatori software che vogliono diventare esperti di coding agent senza partire da competenze AI avanzate.
**Obiettivo:** capire, usare, progettare e governare coding agent moderni in progetti reali, locali, cloud ed enterprise.

> Nota di aggiornamento: il panorama strumenti e' stato verificato al 23 maggio 2026 usando fonti ufficiali e recenti. I principi tecnici sono stabili; nomi modelli, prezzi e limiti di piano vanno sempre ricontrollati prima di decisioni operative.

## Fonti e riferimenti principali

- [OpenAI Codex](https://openai.com/codex/)
- [Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/)
- [Codex for almost everything](https://openai.com/index/codex-for-almost-everything/)
- [Anthropic Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [GitHub Copilot docs](https://docs.github.com/en/copilot/get-started/what-is-github-copilot)
- [GitHub Copilot CLI GA](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/)
- [Gemini Code Assist agent mode](https://docs.cloud.google.com/gemini/docs/codeassist/tools-agents/configure-tools)
- [Continue.dev docs](https://docs.continue.dev/index)
- [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP transports specification](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)
- [MCP 2026 roadmap](https://blog.modelcontextprotocol.io/posts/2026-mcp-roadmap/)

## Metodo del corso

Ogni modulo segue la stessa logica: concetto, uso pratico, rischi, checklist. Il filo rosso e' semplice: un coding agent non e' magia, e' un loop di ragionamento, tool use e verifica. Diventare esperti significa progettare bene quel loop.

# Modulo 1 -- Introduzione ai Coding Agent

## Obiettivi del modulo

- Capire i concetti essenziali di Introduzione ai Coding Agent.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Cos'e un coding agent

Un coding agent e' un sistema AI specializzato nello sviluppo software che puo' osservare un ambiente, pianificare azioni, usare strumenti e verificare l'esito. Non si limita a generare testo: legge repository, modifica file, esegue test, interpreta errori, aggiorna il piano e consegna un diff. La sua unita' di lavoro non e' la riga di codice, ma il ciclo obiettivo -> contesto -> azione -> verifica.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Differenza tra LLM, AI assistant e AI agent

Un LLM e' il motore che genera token; un AI assistant e' l'interfaccia conversazionale che usa quel motore; un AI agent aggiunge strumenti, stato operativo e loop di decisione. Nel coding, questa differenza e' enorme: ChatGPT puo' spiegarti un bug, mentre un coding agent puo' cercarlo nel repository, scrivere un test failing, applicare una patch ed eseguire la suite.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Evoluzione: autocomplete -> copiloti -> agenti autonomi

L'evoluzione e' passata da autocomplete locale a copiloti contestuali e poi ad agenti semi-autonomi. L'autocomplete completava una riga; il copilota capiva il file; l'agente capisce task, repository, terminale, test e Git. Questo sposta il developer da scrittore manuale di codice a progettista, reviewer e supervisore di sistemi agentici.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Perche i coding agent stanno cambiando lo sviluppo software

I coding agent cambiano lo sviluppo perche' comprimono il tempo tra intenzione e verifica. Possono esplorare codebase sconosciute, generare boilerplate, scrivere test, fare refactoring ripetitivi e aprire PR. Il loro impatto piu' profondo e' organizzativo: rendono possibile parallelizzare lavoro cognitivo, ma obbligano i team a migliorare specifiche, test e governance.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Limiti reali attuali degli agenti

I limiti reali sono allucinazioni, comprensione parziale, dipendenza dal contesto, fragilita' su build complesse, costi, latenza e rischi di sicurezza. Un agente puo' essere brillante su un file e pericoloso su un sistema regolato. La regola professionale e': fidati del processo verificato, non del tono sicuro della risposta.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Quando usarli e quando evitarli

Usali per esplorazione, test, refactoring incrementale, bug fixing riproducibile, documentazione, migrazioni meccaniche e prototipi. Evitali o limita fortemente autonomia per deploy, dati reali, segreti, comandi distruttivi, patch di sicurezza senza review e migrazioni database irreversibili.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 2 -- Fondamenti Tecnici

## Obiettivi del modulo

- Capire i concetti essenziali di Fondamenti Tecnici.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Come funzionano i Large Language Model

Un Large Language Model predice token sulla base del contesto. Nel codice, i token rappresentano parole, simboli, indentazione, identificatori e frammenti sintattici. Il modello non esegue codice internamente: produce ipotesi plausibili. La qualita' professionale arriva quando queste ipotesi vengono collegate a strumenti reali come compilatori, test, linter e runtime.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Context window, token e memoria

Il contesto e' il carburante dell'agente. Un prompt brillante su contesto sbagliato produce codice sbagliato. Devi progettare README, AGENTS.md, documentazione architetturale, script test, esempi e vincoli in modo che l'agente non debba indovinare.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Tool calling e function calling

Tool calling e function calling permettono al modello di invocare funzioni esterne con parametri strutturati. Il modello decide che serve leggere un file o eseguire un test; il runtime esegue l'azione; l'output torna nel contesto. Questo trasforma il modello da generatore di testo a controller di un ambiente.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP (Model Context Protocol)

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Ragionamento iterativo e planning

Il planning e' utile quando il task ha dipendenze, rischi o piu' file. Un buon piano e' breve, falsificabile e aggiornabile. Il loop sano e': analizza, pianifica, modifica poco, verifica, correggi. Se l'agente salta subito alla patch su un task ambiguo, va riportato alla fase di osservazione.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Agenti single-step vs multi-step

Un agente single-step produce una risposta o patch in un colpo solo; e' adatto a snippet e spiegazioni. Un agente multi-step mantiene stato, usa tool ripetutamente e reagisce agli errori; e' necessario per bug fixing, refactoring, test generation, migrazioni e PR autonome.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Sistemi multi-agent

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prompt engineering per coding agent

Per i coding agent il prompt efficace assomiglia a una mini-specifica: obiettivo, contesto, vincoli, criteri di accettazione, tool ammessi e verifica. Evita prompt vaghi come 'sistema questo codice'. Meglio: 'aggiungi rate limiting a POST /login usando Redis gia' presente, con test per limite superato e reset finestra'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 3 -- Panorama degli Strumenti nel 2026

## Obiettivi del modulo

- Capire i concetti essenziali di Panorama degli Strumenti nel 2026.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## OpenAI Codex

Codex e' il coding agent di OpenAI per lavorare su repository, modificare file, eseguire comandi e verificare risultati in un workspace agentico. Nel 2026 le comunicazioni ufficiali evidenziano app desktop, Windows, browser in-app, SSH/devbox, PR review, plugin e MCP. Usalo per task end-to-end, refactoring, test e migrazioni; resta prudente su permessi shell, costi e dati sensibili.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Anthropic Claude Code

Claude Code e' un agente terminal-first di Anthropic. Vive nella CLI, legge codebase, pianifica feature, fa debug e si integra bene con pipeline Unix. Il file CLAUDE.md e' una memoria progettuale importante. E' forte su repository complessi, ma richiede policy chiare su comandi, filesystem e segreti.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## GitHub Copilot

Copilot nel 2026 e' una piattaforma: autocomplete, chat, agent mode, cloud agent, CLI e code review. E' ideale per team gia' centrati su GitHub e VS Code. Va governato con attenzione: policy dati, costi, autorizzazioni repository e limiti della review automatica.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Microsoft Copilot Workspace

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Cursor

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Windsurf

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Google Gemini Code Assist

Gemini Code Assist offre agent mode in VS Code e IntelliJ, con contesto del progetto, tool integrati, supporto MCP e approvazione dei piani/tool. E' particolarmente naturale in ambienti Google Cloud. Alcune capacita' possono essere preview o soggette a disponibilita' e limiti enterprise.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Continue.dev

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Strumenti open source alternativi

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Confronto reale tra le piattaforme

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 4 -- IDE e Ambienti di Sviluppo

## Obiettivi del modulo

- Capire i concetti essenziali di IDE e Ambienti di Sviluppo.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## VS Code come piattaforma AI-first

VS Code e' diventato una piattaforma AI-first perche' combina editor, terminale, Git, estensioni, language server, dev container e agent mode. Un repository preparato per VS Code dovrebbe includere README, AGENTS.md, script standard, estensioni consigliate e istruzioni Copilot/agent.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Stato di Eclipse IDE nel 2026

Eclipse nel 2026 non e' il centro dell'innovazione agentica, ma resta importante in Java enterprise, RCP, PDE, OSGi e plugin legacy. La strategia pratica e' usare agenti da CLI o VS Code per analisi e refactoring, poi validare compatibilita', target platform e runtime dentro Eclipse.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## IntelliJ + AI

IntelliJ e' forte per Java, Kotlin, Spring e refactoring strutturali. Gli agenti beneficiano dell'indicizzazione JetBrains, della navigazione simbolica e dei test integrati. Per backend enterprise, IntelliJ piu' un agente CLI e' spesso una combinazione molto robusta.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Terminali AI-powered

Il terminale e' il luogo naturale dell'agente: rg, git, test runner, build tool, Docker e log sono tutti li'. Ma e' anche il luogo piu' rischioso. Classifica i comandi: lettura e test sono generalmente sicuri; installazioni e rete richiedono cautela; delete, reset, deploy e modifiche DB richiedono approvazione esplicita.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## CLI agentiche

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Remote development e container

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Docker/Podman per agenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Configurazioni enterprise

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 5 -- Come Lavora Davvero un Coding Agent

## Obiettivi del modulo

- Capire i concetti essenziali di Come Lavora Davvero un Coding Agent.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Analisi del repository

Un agente competente parte da struttura, package manager, framework, entry point, test, CI e documentazione. Comandi come rg --files, rg TODO e git diff danno piu' valore di un prompt lungo. L'obiettivo e' costruire una mappa minima prima di toccare codice.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Comprensione dell'architettura

L'agente deve capire layer, confini e flussi: controller, service, repository, eventi, code, API esterne e database. Una pagina docs/architecture.md aggiornata riduce drasticamente allucinazioni e refactoring sbagliati.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Dependency graph

Il dependency graph mostra impatto e rischio: chi chiama cosa, quali test coprono il percorso, quali contratti pubblici non vanno rotti. Per refactoring Java enterprise, call hierarchy e usage search valgono piu' di una spiegazione generica.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Refactoring automatico

Il refactoring automatico funziona se e' incrementale e verificato: rinomina, estrazione classi, migrazione API deprecate, riduzione duplicazione, aggiornamento test. Non chiedere 'migliora l'architettura'; chiedi un refactoring con obiettivo misurabile e comportamento invariato.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Generazione di test

Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Bug fixing autonomo

Il bug fixing sano segue una disciplina: riproduci, scrivi test failing, individua causa, applica fix minimo, esegui test mirati, controlla regressioni. Se l'agente propone una patch senza riproduzione, il rischio di fix cosmetico e' alto.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esecuzione di comandi shell

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Navigazione file e codice

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Modifica multi-file

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Verifica automatica del risultato

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 6 -- Context Engineering

## Obiettivi del modulo

- Capire i concetti essenziali di Context Engineering.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Perche il context engineering e piu importante del prompt

Il contesto e' il carburante dell'agente. Un prompt brillante su contesto sbagliato produce codice sbagliato. Devi progettare README, AGENTS.md, documentazione architetturale, script test, esempi e vincoli in modo che l'agente non debba indovinare.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Come strutturare un repository per gli agenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## README efficaci

Un README efficace per agenti spiega cosa fa il progetto, stack, setup, comandi test, architettura breve, convenzioni e troubleshooting. Deve essere scritto per umani e agenti: chiaro, aggiornato, con comandi copiabili e senza segreti.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## AGENTS.md e CLAUDE.md

AGENTS.md e CLAUDE.md sono istruzioni persistenti. Devono contenere comandi ufficiali, regole architetturali, policy di sicurezza, stile test e limiti di autonomia. Sono il modo piu' economico per migliorare stabilmente il comportamento degli agenti su un repository.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prompt persistenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Knowledge injection

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Retrieval Augmented Generation (RAG)

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Indicizzazione del codice

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Gestione dei token

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Tecniche anti-allucinazione

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 7 -- Coding Agent Locali

## Obiettivi del modulo

- Capire i concetti essenziali di Coding Agent Locali.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Modelli locali vs cloud

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Ollama

Ollama semplifica l'esecuzione locale di modelli. Il flusso tipico e': scaricare un coder model, avviare il runtime, collegarlo a Continue o a un agent custom e misurare qualita' sui propri task. Non valutare un modello locale su demo banali: testalo su bug e refactoring reali.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## GPU, VRAM e quantizzazione

VRAM e quantizzazione determinano esperienza locale. 8 GB bastano per modelli piccoli quantizzati; 12-16 GB migliorano l'usabilita'; 24 GB sono una soglia consumer molto interessante. Q4 risparmia memoria ma perde qualita'; Q5/Q6 spesso sono il compromesso migliore.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Qwen, DeepSeek, Llama e Mistral

Qwen, DeepSeek, Llama e Mistral rappresentano famiglie importanti per coding locale e ibrido. La scelta non va fatta per tifo: confronta licenza, dimensione, quantizzazione, performance su Java/TypeScript/Python, supporto tool calling e comportamento sui tuoi repository.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Setup locale completo

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Privacy e sicurezza

La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prestazioni reali su hardware consumer

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Hybrid cloud/local architectures

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 8 -- MCP e Tool Ecosystem

## Obiettivi del modulo

- Capire i concetti essenziali di MCP e Tool Ecosystem.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Architettura MCP

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP server

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP client

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Tool discovery

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## HTTP MCP vs STDIO MCP

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Creazione di un MCP server custom

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP per database

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP per filesystem

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## MCP per browser automation

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Sicurezza degli MCP tool

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 9 -- Agenti per Backend Enterprise

## Obiettivi del modulo

- Capire i concetti essenziali di Agenti per Backend Enterprise.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Spring Boot + coding agent

Su Spring Boot gli agenti funzionano bene quando il progetto ha layer chiari: controller sottili, service per business logic, repository per dati, DTO separati dalle entity, validation esplicita e test MockMvc/service. Il prompt deve specificare Java version, stile injection, policy error handling e test richiesti.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Java enterprise modernization

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Refactoring legacy

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Generazione API REST

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## gRPC e agenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Oracle integration

Con Oracle l'agente puo' aiutare a scrivere query, ma non deve avere accesso mutante libero. Usa viste read-only, bind variables, row limit, masking PII, explain plan e review DBA. Mai eseguire DML generato da AI in produzione senza approvazione.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## SQL generation e review

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Microservizi

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Event-driven architecture

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Testing enterprise

Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 10 -- Agenti per Automazione e Workflow

## Obiettivi del modulo

- Capire i concetti essenziali di Agenti per Automazione e Workflow.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## n8n

n8n e' utile per collegare agenti a workflow visuali: issue triage, notifiche, approvazioni, report, ticket e integrazioni SaaS. Il punto forte non e' sostituire l'agente, ma incapsulare passi deterministici attorno a decisioni AI controllate.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## UiPath e agenti AI

Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Agent orchestration

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## LangChain

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## LangGraph

LangGraph modella workflow agentici come grafi di stato. E' prezioso quando servono controllo, retry, human approval, persistenza e osservabilita'. Per processi enterprise e' spesso piu' sano di un agente lasciato in un loop libero.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Workflow grafici vs agenti autonomi

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Sistemi human-in-the-loop

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Retry, fallback e resilienza

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Agenti schedulati

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Multi-tool orchestration

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 11 -- Sistemi Multi-Agent

## Obiettivi del modulo

- Capire i concetti essenziali di Sistemi Multi-Agent.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Agente orchestratore

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Agenti specialisti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Routing intelligente

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Pianificazione dei task

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Supervisione

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Shared memory

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Comunicazione tra agenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Sistemi gerarchici

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Swarm AI

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Auto-debugging collaborativo

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 12 -- Coding Agent per Frontend

## Obiettivi del modulo

- Capire i concetti essenziali di Coding Agent per Frontend.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## React e agenti

Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Flutter e agenti

Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Generazione UI

Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Design system

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Testing frontend

Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Refactoring componenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## State management

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Performance optimization

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Accessibilita

Nel frontend l'agente accelera componenti, refactoring, test e accessibilita, ma tende a layout generici se non riceve una direzione visiva. Specifica design system, stati, breakpoint, contrasto, navigazione tastiera, performance e criteri visuali verificabili con screenshot o browser automation.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Prompt visuali

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 13 -- Testing, Qualita e Sicurezza

## Obiettivi del modulo

- Capire i concetti essenziali di Testing, Qualita e Sicurezza.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Test automatici

Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Static analysis

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Security review

La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Vulnerability detection

La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Hallucination detection

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Controllo qualita del codice

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## AI-generated bugs

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Benchmarking agenti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Governance enterprise

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Auditabilita

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 14 -- DevOps e CI/CD Agentico

## Obiettivi del modulo

- Capire i concetti essenziali di DevOps e CI/CD Agentico.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Pipeline AI-assisted

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## GitHub Actions

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Azure DevOps

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Agenti in CI

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Review automatica PR

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Merge assistiti

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Infrastructure as Code

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Kubernetes e AI

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Deployment automatici

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Incident analysis

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 15 -- Caso Studio Reale: Modernizzazione Plugin Eclipse Legacy

## Obiettivi del modulo

- Capire i concetti essenziali di Caso Studio Reale: Modernizzazione Plugin Eclipse Legacy.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Analisi di un plugin legacy

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Reverse engineering da JAR

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Compatibilita nuove versioni

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Migrazione API Eclipse

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Conversione XML -> Java

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Maven plugin generation

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Testing compatibilita

Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Packaging e distribuzione

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Strategia con Codex/Claude Code

Claude Code e' un agente terminal-first di Anthropic. Vive nella CLI, legge codebase, pianifica feature, fa debug e si integra bene con pipeline Unix. Il file CLAUDE.md e' una memoria progettuale importante. E' forte su repository complessi, ma richiede policy chiare su comandi, filesystem e segreti.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Architettura moderna finale

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 16 -- Coding Agent Enterprise

## Obiettivi del modulo

- Capire i concetti essenziali di Coding Agent Enterprise.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Restrizioni bancarie e compliance

La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Proxy enterprise

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Gestione segreti

La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Audit logging

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Controllo accessi

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## DLP e AI

La sicurezza non e' un plugin finale: e' una proprieta' del workflow. Applica least privilege, secret scanning, DLP, audit log, approvazione per azioni mutanti, separazione dev/staging/prod e review umana per dati sensibili. Gli agenti trovano pattern, ma non sostituiscono threat modeling e scanner.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## On-premise AI

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Hybrid AI governance

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Cost management

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Strategie enterprise realistiche

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Modulo 17 -- Open Source e Futuro degli Agenti

## Obiettivi del modulo

- Capire i concetti essenziali di Open Source e Futuro degli Agenti.
- Applicarli in un workflow di sviluppo reale.
- Riconoscere rischi, limiti e verifiche necessarie.

## Ecosistema open source

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## OpenHands

OpenHands/OpenDevin rappresentano la spinta open source verso agenti software engineering completi: ambiente, shell, editor, task e verifica. Sono utili per studiare architetture, sperimentare e ridurre lock-in, ma richiedono competenza per produzione.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## OpenDevin

OpenHands/OpenDevin rappresentano la spinta open source verso agenti software engineering completi: ambiente, shell, editor, task e verifica. Sono utili per studiare architetture, sperimentare e ridurre lock-in, ma richiedono competenza per produzione.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## AutoGen

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## CrewAI

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Semantic Kernel

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Evoluzione prevista 2026-2030

L'evoluzione e' passata da autocomplete locale a copiloti contestuali e poi ad agenti semi-autonomi. L'autocomplete completava una riga; il copilota capiva il file; l'agente capisce task, repository, terminale, test e Git. Questo sposta il developer da scrittore manuale di codice a progettista, reviewer e supervisore di sistemi agentici.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Dove stanno andando Microsoft/OpenAI/Anthropic

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Professioni che cambieranno

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Skill importanti per il futuro

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

**Checklist pratica:**

- Qual e' l'obiettivo verificabile?
- Quale contesto serve davvero all'agente?
- Quali tool puo' usare e quali richiedono approvazione?
- Quali test o controlli dimostrano che il risultato e' corretto?
- Quali rischi residui devono essere dichiarati a un reviewer umano?

## Esercizio del modulo

Scegli un repository reale o demo. Formula un task piccolo ma completo usando questo template:

```text
Obiettivo: ...
Contesto: ...
Vincoli: ...
Tool ammessi: ...
Verifica obbligatoria: ...
Output atteso: file modificati, test eseguiti, rischi residui.
```

# Laboratori Pratici

## Lab 1 -- Primo coding agent locale

Crea un repository demo, chiedi una feature piccola, fai eseguire i test e revisiona il diff.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 2 -- Setup Ollama + VS Code

Installa Ollama, scarica un modello coder, collega Continue o un'estensione compatibile e testa su file singolo.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 3 -- Creazione MCP server

Crea un server MCP read-only con tool list_projects, get_project_status e search_docs.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 4 -- Agent che modifica codice Java

Aggiungi validazione a un endpoint Spring Boot con DTO, error handler e test MockMvc.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 5 -- Agent che usa Oracle

Progetta un tool read-only con bind variables, row limit, masking PII, timeout e audit.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 6 -- Agent + n8n

Crea workflow issue triage: nuova issue, classificazione AI, label, assegnazione, commento riepilogo.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 7 -- Agent multi-tool

Combina GitHub, filesystem e test runner per leggere issue, modificare codice e preparare PR summary.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 8 -- Agent che testa automaticamente

Da un bug report genera test failing, implementa fix minimo ed esegui test mirati.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 9 -- Refactoring di codice legacy

Usa golden master test, diff piccoli e review umana per refactoring incrementale.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

## Lab 10 -- Costruzione di un mini Claude Code open source

Costruisci una CLI con loop REPL, read/write file con conferma, shell allowlist, modello locale/API e log sessione.

**Criterio di successo:** il risultato e' riproducibile, verificato e documentato con comandi eseguiti e rischi residui.

# Progetto Finale

## Realizzazione di un Coding Agent Enterprise Completo

Costruisci un agente enterprise per repository Java/Spring con integrazione IDE, MCP tools, database read-only, Git integration, testing automatico, planning multi-step, supporto cloud+locale, dashboard e logging.

## IDE integration

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## MCP tools

MCP standardizza il collegamento tra host AI, client e server di strumenti. Un server MCP puo' esporre tool, risorse e prompt; i transport principali sono stdio per locale e Streamable HTTP per remoto. Il valore e' riuso e interoperabilita'; il rischio e' dare troppa capacita' operativa senza sandbox, audit e least privilege.

## Database tools

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Git integration

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Testing automatico

Un coding agent professionale deve verificare. Ogni modifica dovrebbe dichiarare test aggiunti, test eseguiti, test non eseguiti e rischi residui. Parti da test mirati e sali a build, lint, typecheck, integration test e smoke test quando il rischio lo richiede.

## Planning multi-step

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Supporto Java/Spring

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Workflow enterprise

In enterprise l'agente e' una capacita' governata: modello approvato, proxy, RBAC, audit, logging, cost control, policy dati e approvazioni. La domanda non e' solo 'funziona?', ma 'possiamo dimostrare chi ha fatto cosa, con quali dati, strumenti e verifiche?'.

## Modelli cloud + locali

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

## Dashboard e logging

Questo tema va trattato in modo operativo: definisci obiettivo, contesto, strumenti ammessi, vincoli, criteri di accettazione e verifica. Per uno sviluppatore, la competenza non sta nel chiedere all'AI di 'fare meglio', ma nel trasformare lavoro ambiguo in passi verificabili. Chiedi sempre file coinvolti, motivazione tecnica, test e rischi residui.

# Appendici

## Glossario completo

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

```text
Developer: IDE/CLI -> coding agent -> filesystem -> test runner -> Git -> modello cloud/locale
Enterprise: IDE/CLI -> AI gateway -> policy engine -> model router -> MCP gateway -> audit log
Multi-agent: Supervisor -> Planner -> Implementer -> Tester -> Security reviewer -> Documentation agent
```

## Checklist repository AI-ready

- README aggiornato.
- AGENTS.md, CLAUDE.md o istruzioni equivalenti.
- Script test, lint e format standard.
- Setup locale riproducibile.
- Architettura e decisioni documentate.
- Policy su segreti e comandi vietati.
- CI funzionante e test veloci.

## Hardware consigliato

- Minimo locale: 16 GB RAM, SSD, modello piccolo quantizzato.
- Buono consumer: 32-64 GB RAM, GPU 12-24 GB VRAM.
- Enterprise: GPU server, model serving, monitoring, isolamento tenant e team MLOps.

## Costi reali cloud vs locale

Il costo totale include licenze, token, richieste premium, minuti CI, hardware, energia, manutenzione, tempo umano e rischio. Il cloud vince spesso su qualita' e velocita'; il locale vince su controllo e privacy per task mirati.

## Prompt template professionali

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

1. Consolida software engineering: Git, test, API, database, CI/CD, sicurezza.
2. Impara fondamenti AI pratici: token, context, embeddings, RAG, tool calling.
3. Diventa power user di Codex, Claude Code, Copilot, Cursor o equivalenti.
4. Progetta repository AI-ready con istruzioni persistenti e test affidabili.
5. Crea MCP server sicuri e tool interni con least privilege.
6. Studia governance enterprise: DLP, audit, RBAC, cost control, compliance.
7. Misura risultati: tempo, difetti, costo, review findings, developer experience.

# Conclusione

Diventare esperto di coding agent non significa conoscere l'ultimo nome di modello. Significa saper progettare contesto, strumenti, vincoli e verifiche. Il valore umano si sposta su obiettivi corretti, architettura, sicurezza, review e responsabilita'. Questa e' la disciplina dell'agentic software engineering.
