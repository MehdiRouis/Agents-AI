Lance un nouveau cycle complet du pipeline multi-agents pour la feature demandée.

Lis et applique les règles de l'orchestrateur : @agents/orchestrator/rules.md

**Mode : entièrement automatique.**

1. Crée un cycle ID au format CYCLE-YYYYMMDD-NNN
2. Initialise `/temp/journal-<cycle-id>.md` et `/temp/status.md`
3. Exécute le pipeline complet en utilisant l'outil **Agent** pour chaque sous-agent (voir section "Agent Spawning" dans les règles)
4. Seul point d'arrêt obligatoire : `HUMAN_APPROVAL` — présente le rapport d'acceptance à l'utilisateur et attends sa décision

Toutes les autres étapes (PO, TL, Arch, Dev, QA, Security) s'enchaînent de façon autonome sans interruption.

Demande initiale :
$ARGUMENTS
