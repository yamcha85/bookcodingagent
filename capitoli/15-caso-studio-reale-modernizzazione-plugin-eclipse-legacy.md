# Capitolo 15 -- Caso Studio Reale: Modernizzazione Plugin Eclipse Legacy

**Corso:** Coding Agent e Agentic Software Engineering (edizione 2026)
**Livello:** universitario / professionalizzante
**Ultimo aggiornamento:** 23 maggio 2026

## Abstract

Il capitolo sviluppa un caso di studio completo: modernizzazione di un plugin Eclipse legacy. Si analizzano reverse engineering, compatibilita', migrazione API, conversione XML/Java, build Maven/Tycho, testing, packaging e strategia con agenti.

## Prerequisiti

- Java
- Conoscenza di base di Eclipse plugin/RCP
- Nozioni di build Maven

## Risultati di apprendimento

- Analizzare un plugin legacy
- Pianificare migrazione incrementale
- Usare agenti per reverse engineering controllato
- Definire architettura finale moderna

## Inquadramento teorico

Questo capitolo affronta **Caso Studio Reale: Modernizzazione Plugin Eclipse Legacy** con un'impostazione sistematica. L'agentic software engineering non deve essere confuso con l'uso occasionale di una chat generativa: e' una disciplina di progettazione del lavoro software in cui modelli linguistici, strumenti, contesto, policy e verifiche formano un sistema. La competenza richiesta allo sviluppatore non diminuisce; cambia collocazione. Meno tempo viene speso su operazioni ripetitive, piu' tempo deve essere investito in specificazione, controllo, architettura e responsabilita'.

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

## 1. Analisi di un plugin legacy

La modernizzazione di plugin Eclipse richiede competenze specifiche: manifest OSGi, extension point, target platform, PDE, Tycho, SWT/JFace e packaging p2. Un agente puo' accelerare analisi e migrazione, ma non deve sostituire la validazione runtime.

Reverse engineering da JAR deve rispettare licenze e proprieta' intellettuale. Anche quando tecnicamente possibile, va trattato come attivita' controllata e documentata. L'obiettivo e' ricostruire compatibilita' e build riproducibile, non produrre una riscrittura opaca.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 2. Reverse engineering da JAR

La modernizzazione di plugin Eclipse richiede competenze specifiche: manifest OSGi, extension point, target platform, PDE, Tycho, SWT/JFace e packaging p2. Un agente puo' accelerare analisi e migrazione, ma non deve sostituire la validazione runtime.

Reverse engineering da JAR deve rispettare licenze e proprieta' intellettuale. Anche quando tecnicamente possibile, va trattato come attivita' controllata e documentata. L'obiettivo e' ricostruire compatibilita' e build riproducibile, non produrre una riscrittura opaca.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 3. Compatibilita nuove versioni

Il tema "Compatibilita nuove versioni" va interpretato all'interno del capitolo "Caso Studio Reale: Modernizzazione Plugin Eclipse Legacy" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 4. Migrazione API Eclipse

Eclipse resta importante in contesti Java enterprise, RCP, PDE, OSGi e plugin legacy. Il suo ruolo nel 2026 e' piu' specialistico rispetto a VS Code, ma non secondario. Molte organizzazioni possiedono asset critici sotto forma di plugin, target platform e build Tycho.

L'uso di agenti con Eclipse richiede distinzione tra modifica e validazione. Un agente puo' editare codice da CLI o VS Code, ma la verifica di compatibilita' puo' richiedere runtime Eclipse, installazione p2 e test UI specifici.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 5. Conversione XML -> Java

Nel backend Java/Spring, l'agente lavora bene quando il progetto possiede convenzioni stabili: controller sottili, service per logica di dominio, repository per accesso dati, DTO separati dalle entity e test per layer. La specifica deve citare queste regole.

API REST e gRPC richiedono attenzione a compatibilita', error handling, validazione, versionamento e contract test. Un agente puo' produrre scheletro rapidamente, ma la correttezza del contratto e' una responsabilita' architetturale.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 6. Maven plugin generation

La modernizzazione di plugin Eclipse richiede competenze specifiche: manifest OSGi, extension point, target platform, PDE, Tycho, SWT/JFace e packaging p2. Un agente puo' accelerare analisi e migrazione, ma non deve sostituire la validazione runtime.

Reverse engineering da JAR deve rispettare licenze e proprieta' intellettuale. Anche quando tecnicamente possibile, va trattato come attivita' controllata e documentata. L'obiettivo e' ricostruire compatibilita' e build riproducibile, non produrre una riscrittura opaca.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 7. Testing compatibilita

I test sono il principale meccanismo di trasformazione dell'output dell'agente in evidenza. Un agente puo' generare codice plausibile; i test stabiliscono se il comportamento richiesto e' preservato o raggiunto. La distinzione tra test unitari, integrazione, contract, end-to-end e smoke test rimane essenziale.

Nel lavoro con agenti, un buon report di verifica indica test aggiunti, test eseguiti, test non eseguiti e ragioni. L'assenza di questa informazione riduce la consegna a una proposta non certificata.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 8. Packaging e distribuzione

Il tema "Packaging e distribuzione" va interpretato all'interno del capitolo "Caso Studio Reale: Modernizzazione Plugin Eclipse Legacy" come componente di un sistema agentico piu' ampio. In un corso universitario non e' sufficiente conoscere la definizione nominale: occorre comprenderne funzione, vincoli, relazioni con gli altri componenti e criteri di valutazione.

La domanda didattica fondamentale e': quale evidenza permette di dire che questo componente migliora il processo di sviluppo? La risposta deve includere qualita' del codice, sicurezza, tracciabilita', costo, esperienza dello sviluppatore e possibilita' di verifica indipendente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 9. Strategia con Codex/Claude Code

OpenAI Codex rappresenta una classe di agenti orientati a task di sviluppo end-to-end. La documentazione e le comunicazioni ufficiali del 2026 descrivono un'esperienza capace di lavorare su repository, gestire file, usare terminali, integrare ambienti di sviluppo e sostenere flussi di verifica. Il punto rilevante non e' solo la generazione di codice, ma la capacita' di operare in un workspace.

In ambito universitario Codex e' un caso di studio utile per comprendere il passaggio da assistant a agente. L'interazione non e' piu' domanda-risposta, ma assegnazione di un compito con vincoli e prove. La valutazione deve includere qualita' del piano, minimalita' del diff, correttezza dei test, gestione delle incertezze e rispetto delle policy dell'ambiente.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## 10. Architettura moderna finale

L'analisi del repository precede ogni modifica responsabile. Un agente deve identificare linguaggi, package manager, struttura dei moduli, test, CI, convenzioni, documentazione e dipendenze. Senza questa fase, il rischio e' applicare pattern generici a un sistema specifico.

La comprensione architetturale non richiede che l'agente 'veda tutto' simultaneamente. Richiede una rappresentazione utile: layer, flussi, contratti pubblici, dipendenze critiche e test di copertura. Il dependency graph consente di stimare impatto prima del diff.

### Implicazioni per la pratica

Dal punto di vista operativo, lo studente deve chiedersi quali assunzioni vengono introdotte, quali evidenze possono confermarle e quali limiti vanno comunicati a un reviewer umano. Ogni applicazione professionale dovrebbe produrre almeno tre artefatti: una specifica del task, un diff o output controllabile e una prova di verifica.

### Criteri di valutazione

- Correttezza rispetto al requisito, non solo plausibilita' del codice.
- Aderenza alle convenzioni del progetto e ai vincoli architetturali.
- Minimizzazione del rischio tramite test, review e tracciabilita'.
- Chiarezza nella dichiarazione di cio' che non e' stato verificato.

## Caso di studio

Un plugin senza build riproducibile viene ricostruito partendo da MANIFEST.MF, extension point e dipendenze. L'agente aiuta a mappare API deprecate e generare pom Tycho, ma la certificazione finale avviene installando l'update site in una Eclipse target platform.

### Analisi del caso

Il caso mostra che l'adozione di agenti non e' un problema meramente tecnico. Essa modifica responsabilita', tempi, interfacce di lavoro e criteri di qualita'. In una valutazione universitaria, la soluzione proposta deve essere giudicata non soltanto per funzionamento immediato, ma per manutenibilita', sicurezza, spiegabilita' e trasferibilita' ad altri contesti.

## Errori comuni

- Confondere output fluido con output corretto.
- Delegare task ambigui senza criteri di accettazione.
- Usare tool potenti senza least privilege e logging.
- Non distinguere prototipo, codice di produzione e codice regolato.
- Misurare la produttivita' solo in righe di codice o velocita' apparente.

## Esercizi

1. Scrivere piano di migrazione in dieci passi.
2. Elencare artifact necessari per distribuire un plugin Eclipse.
3. Definire test minimi per compatibilita' UI.

## Domande di autovalutazione

1. Quale parte del capitolo riguarda il modello linguistico e quale riguarda il sistema che lo circonda?
2. Quali decisioni devono rimanere sotto responsabilita' umana?
3. Quali metriche useresti per misurare se l'approccio proposto migliora davvero il processo software?
4. Quali rischi sarebbero accettabili in un progetto didattico ma non in produzione?

## Riferimenti essenziali

- [OpenAI Codex](https://openai.com/codex/)
- [OpenAI, Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/)
- [Anthropic, Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [GitHub Docs, About GitHub Copilot coding agent](https://docs.github.com/en/copilot/concepts/coding-agent/coding-agent)
- [VS Code Docs, Using agents in Visual Studio Code](https://code.visualstudio.com/docs/copilot/agents/overview)
- [Model Context Protocol, Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol, Specification architecture](https://modelcontextprotocol.io/specification/2025-06-18/architecture)
