# Applicability Triage & Two-Zone Report

Use this reference to classify every inspected brick and format the final
conversational report (translated into the user's language).

## 1. Fixed Verdict Taxonomy

Assign exactly one primary verdict per evaluated area, plus the transversal
`Non vérifié` status whenever live official verification is blocked:

| Verdict | Meaning | Typical handoff |
| :--- | :--- | :--- |
| **`Adoptable maintenant`** | Verified compatibility with the repo's runtime/ecosystem, concrete gain proportional to effort, bounded blast radius. | Layer 1 tooling → `repo-modernizer-acrazie`; simple Layer 2 lib → authorized implementation task. |
| **`À auditer`** | High potential value, but structural impact, Layer 3 shift, subtle compatibility risk, or multi-candidate trade-off requires deep evaluation first. | `audit-repository-acrazie` with a concrete bounded decision question. |
| **`Garder l'existant`** | Incumbent already fits well, or switching cost exceeds verified gain. | None (record why to prevent future churn). |
| **`Écarté (Faux ami)`** | Modern, lightweight, or popular alternative explicitly rejected because of incompatibility, immaturity, missing required plugins/features, or disproportionate churn. | None (warn against premature adoption). |
| **`Non vérifié`** *(transversal)* | Official source inaccessible or contradictory (`Dependent-Step Suspension`). Do not recommend or discard from model memory. | Re-check when official sources are reachable. |

## 2. Live Verification Evidence Rules

For every candidate mentioned in the report:
- Verify against current official sources (Context7, official docs, package
  registry metadata, GitHub releases) for the repository's actual runtime and
  target version.
- Record **source locator**, **version applicability**, and **verification
  date**.
- Distinguish **observed repository facts** (manifests, lockfiles, call sites)
  from **upstream documented claims** (published benchmarks, bundle claims).
  Never present an upstream benchmark as a measured project result.

## 3. Two-Zone Report Structure

Keep the report concise, scannable, and strictly partitioned into two zones so
ambitious ideas never dilute pragmatic wins:

```markdown
## Stack Radar — <Repository / Scope>

### 1. Périmètre inspecté
- Couches couvertes, manifests/runtimes observés, et éventuelles zones exclues.

### 2. Zone 1 — Pistes pragmatiques (Applicabilité vérifiée)
| Couche | Existant (observé) | Candidat vérifié | Verdict | Gain concret (Prod vs Dev/CI) | Effort & contraintes locales | Prochaine étape |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ... | ... | ... | `Adoptable maintenant` / `À auditer` | ... | ... | ... |

### 3. Zone 2 — Horizon ambitieux / Avant-garde (Couche 3 & Émergents)
*(Pistes modernes ou ruptures de stack signalées même sans douleur urgente — jamais mélangées aux quick wins.)*
| Couche | Existant | Piste ambitieuse | Maturité vérifiée | Coût de bascule | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ... | ... | ... | ... | ... | `À auditer` / `Non vérifié` |

### 4. Faux amis écartés (`Écarté (Faux ami)`)
- **<Candidat>** : pourquoi il paraît attractif, et preuve locale/officielle qui le disqualifie pour ce projet.

### 5. Éléments à conserver (`Garder l'existant`)
- Briques déjà modernes/adaptées ou où le coût de changement n'est pas justifié.

### 6. Decisions, Evidence & Limits
- **Decisions**: périmètre scanné et handoffs proposés (aucune mutation effectuée).
- **Evidence**: tableau compact des sources officielles consultées (fait, source, version/applicabilité, date, statut).
- **Limits**: candidats `Non vérifié`, benchmarks amont non mesurés localement, et risques résiduels.
```

## 4. Handoff Discipline & Opt-In Persistence

- Never invoke `repo-modernizer-acrazie`, `audit-repository-acrazie`, or file
  mutations implicitly from a report. Present exact, ready-to-use next-step
  options and wait for user approval.
- Keep the output conversational by default. Only write a snapshot file (e.g.,
  `docs/stack-radar/YYYY-MM-DD-radar.md` or a user-chosen path) when the user
  explicitly requests saving it and confirms the path; never commit it
  automatically.
