# Agents — Multi-Agent System

Ce répertoire contient les règles de tous les agents du pipeline.

## Commandes disponibles

| Commande | Agent | Usage |
|---|---|---|
| `/cycle` | Orchestrateur | Démarre un cycle complet |
| `/po` | Product Owner | Clarification & spec fonctionnelle |
| `/tl` | Tech Lead | Stratégie (Mode 1) ou Go/No-Go (Mode 2) |
| `/arch` | Architecte Senior | Délégation (Mode 1) ou Validation (Mode 2) |
| `/dev` | Développeur Senior | Implémentation Node.js / Angular |
| `/qa` | QA Engineer | Validation des tests (Jest + Supertest) |
| `/security` | Security Engineer | Audit sécurité OWASP |
| `/doc` | Documentation Engineer | Mise à jour CLAUDE.md + docs/ |

## Pipeline

```
/cycle "feature request"
  → /po    → spec fonctionnelle
  → /tl    → stratégie technique
  → /arch  → tâches dev
  → /dev   → code + PR summary
  → /qa    → rapport tests
  → /arch  → validation technique
  → /security → audit sécurité
  → /tl    → go/no-go
  → /po    → rapport d'acceptance
  → Approbation humaine
  → /doc   → documentation (optionnel)
```

## Fichiers d'état

- `temp/status.md` — cycles actifs
- `temp/journal-<cycle-id>.md` — journal de cycle
- `temp/tech-debt.md` — registre de dette technique

## Documentation projet

Les fichiers `docs/` et ce `CLAUDE.md` sont la source de vérité pour tous les agents.
