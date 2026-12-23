# 0027 — Serena 2.x solo con l'interfaccia `tools`: si resta su 1.7.0 finché il salto non è verificato

- **Status**: Proposed
- **Data**: 2026-12-23
- **Relazione**: protegge [0007](0007-una-memoria-per-livello.md) (memoria di Serena disabilitata) e [0022](0022-standard-condiviso-con-infra-iam-pki.md) (nessuna shell fuori dalle `permission` di opencode); stesso cooldown di [0020](0020-dependabot-e-scala-di-autoaggiornamento.md).

## Contesto
Il pin è `serena-agent==1.7.0`. Su PyPI c'è la 2.1.0 (2026-10-19): la major è
fuori dal cooldown da tempo. Letto il wheel 2.1.0 (2026-12-23):

- **Interfaccia nuova, attiva di default.** `serena_config.template.yml` ha
  `agent_interface: REPL`: l'agente riceve un tool `serena_repl` che esegue
  codice Python, con API che comprendono la shell (`repl/api/shell_api.py`) e
  la memoria (`repl/api/mem_api.py`). In modalità REPL **`excluded_tools` non
  si applica**: valgono `excluded_apis` / `included_apis`.
  Con i nostri file di oggi, quindi, la 2.x riaprirebbe la memoria di Serena
  (contro ADR-0007) e darebbe una shell che scavalca le `permission` di
  opencode (la trappola di `--context agent`, ADR-0022), senza nessun errore.
- **`project.yml` riscritto.** Caricato dalla 2.1.0, il nostro file (template
  1.7.0) viene riscritto: chiavi nuove (`agent_interface`, `excluded_apis`,
  `included_apis`) e via i nostri commenti. `tests/serena/check-project-yml.sh`
  lo rileva già ("riscritto da Serena"): una PR di Dependabot sulla major
  arriverebbe rossa, ed è giusto così.
- I tool di memoria nella modalità `tools` sono ancora i 6 di
  `memory_tools.py` più `onboarding`: l'elenco di ADR-0007 resta valido.
- Altri cambi letti nel CHANGELOG: i progetti non possono più sovrascrivere
  `base_modes` (noi usiamo solo `default_modes`/`added_modes`, vuoti); nei
  progetti "non fidati" i symlink sono ignorati (default
  `trusted_project_path_patterns: ["**"]`, quindi nessun effetto oggi).

## Alternative considerate
| Opzione | Pro | Contro |
|---------|-----|--------|
| **Restare su 1.7.0; salire a 2.x solo con `agent_interface: tools` e il test che lo verifica** | invarianti 0007/0022 intatte; il salto diventa una PR normale | si rimanda la 2.x e i suoi fix; 1.7.0 invecchia |
| Salire subito a 2.x con REPL ed `excluded_apis` per shell e memoria | interfaccia "moderna" consigliata da upstream | l'elenco delle API escluse va mantenuto a ogni release; un'API nuova passa in silenzio, come già successo con i tool di memoria (trappola nota) |
| Salire subito a 2.x con `agent_interface: tools`, senza test | poco lavoro | nessuna garanzia che il valore resti applicato (la doc dice che l'interfaccia è fissata all'avvio, e un progetto attivato dopo l'avvio non la cambia) |
| Togliere Serena | niente da mantenere | si perde il layer simboli (ADR-0006) |

## Decisione
Si resta su `serena-agent==1.7.0`. Il salto alla 2.x si fa in una PR che,
insieme:
1. rigenera `.serena/project.yml` con `serena project create` della versione
   nuova e rimette solo `excluded_tools` (i 7 di ADR-0007);
2. imposta `agent_interface: tools` nel `project.yml` (i client usano
   `--project-from-cwd`, quindi il progetto è attivo all'avvio e l'impostazione vale);
3. estende `tests/serena/check_project_yml.py` perché fallisca se
   `agent_interface` non è `tools`, e aggiunge la mutazione corrispondente;
4. rilegge `memory_tools.py` e l'elenco dei tool della versione nuova;
5. aggiorna il pin nei tre client nella stessa PR (`test-scripts.sh` §3).

## Conseguenze
**Positive:**
- La memoria di Serena resta spenta e nessuna shell passa fuori da opencode,
  anche dopo la major.
- Il controllo è automatico: un `project.yml` senza `agent_interface: tools`
  diventa rosso in CI invece di essere un ricordo di chi ha letto il changelog.

**Negative / costi accettati:**
- Per ora niente fix della 2.x (editing confinato, LSP più recenti).
- Dependabot continuerà a proporre la major: la PR arriverà rossa finché non si
  fa il lavoro sopra. È voluto.

**Da rivedere se:** upstream rende `tools` di nuovo il default, oppure la 1.7.0
riceve un avviso di sicurezza senza fix nella serie 1.x.
