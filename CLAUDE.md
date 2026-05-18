@AGENTS.md

# token-savior — utilisation systématique

Ce projet **doit** s'appuyer sur token-savior pour toute opération de code. Avant tout `Read` ou `Grep` brut, vérifier qu'aucun outil token-savior ne couvre déjà le besoin.

## Initialisation de session (obligatoire)
- À l'ouverture : `mcp__token-savior__set_project_root` avec le chemin du projet.
- Changement de projet en cours de session : `mcp__token-savior__switch_project`.
- Première exploration : `mcp__token-savior__get_project_summary` + `mcp__token-savior__get_structure_summary`.

## Mémoire persistante — protocole 3 couches (toujours dans l'ordre)
1. `mcp__token-savior__memory_index` (~15 tokens) — vérifier si le contexte existe déjà.
2. `mcp__token-savior__memory_search` (~60 tokens) — recherche ciblée si l'index a un hit.
3. `mcp__token-savior__memory_get` (~200 tokens) — uniquement si les deux étapes précédentes sont insuffisantes.

Sauvegarder toute décision structurante avec `mcp__token-savior__memory_save`. Lister/purger via `memory_list`, `memory_delete`, `memory_admin`.

## Matrice d'utilisation — outil obligatoire selon le besoin

### Navigation & lecture de code
| Besoin | Outil token-savior |
|--------|---------------------|
| Trouver un symbole | `find_symbol`, `search_in_symbols` |
| Lire une fonction | `get_function_source` |
| Lire une classe | `get_class_source` |
| Lister fonctions/classes d'un fichier | `get_functions`, `get_classes` |
| Recherche sémantique cross-projet | `search_codebase`, `ts_search` |
| Lister les fichiers | `list_files` |
| Contexte d'édition autour d'un symbole | `get_edit_context` |
| Contexte complet d'un fichier | `get_full_context` |

### Structure & architecture
- `get_project_summary`, `get_structure_summary`
- `get_routes` (routes Next.js), `get_entry_points`
- `get_env_usage` (variables d'environnement utilisées)
- `get_feature_files` (regrouper les fichiers d'une feature)
- `get_db_schema` (schéma DB si présent)
- `analyze_config`, `analyze_docker`

### Dépendances & impact
| Question | Outil |
|----------|-------|
| Qu'est-ce qui dépend de X ? | `get_dependents`, `get_file_dependents` |
| De quoi dépend X ? | `get_dependencies`, `get_file_dependencies`, `get_imports` |
| Quels symboles ont changé ? | `get_changed_symbols`, `get_git_status` |
| Impact d'un changement | `get_change_impact` |
| Chaîne d'appel | `get_call_chain` |
| Cycles d'imports | `find_import_cycles` |
| Code mort | `find_dead_code` |
| Hotspots | `find_hotspots` |
| Duplications sémantiques | `find_semantic_duplicates` |

### Édition de code (toujours préférer ces outils à Edit brut)
- `checkpoint` **avant toute modification non triviale**.
- `edit_lines_in_symbol` — édition surgicale dans un symbole.
- `replace_symbol_source` — remplacement complet d'un symbole.
- `insert_near_symbol` — insertion à proximité d'un symbole.
- `move_symbol` — déplacement de symbole entre fichiers.
- `add_field_to_model` — ajout d'un champ à un modèle.
- `detect_breaking_changes` — vérification après édition.

### Tests & validation
- `find_impacted_test_files` après modification.
- `run_impacted_tests` plutôt que toute la suite.
- `discover_project_actions` + `run_project_action` pour lint/build/test.

### Capture & corpus (sessions longues)
- `capture_put`, `capture_get`, `capture_list`, `capture_search`, `capture_aggregate`, `capture_purge`.
- `corpus_build`, `corpus_query` pour la recherche augmentée.
- `reasoning_save`, `reasoning_list`, `reasoning_search` pour le raisonnement persistant.

### Hygiène
- `get_stats` régulièrement pour surveiller le budget de tokens.
- `reindex` après changements structurels importants.
- `build_commit_summary` avant de rédiger un commit.

## Règles strictes
1. **Jamais** de `Read`/`Grep` brut si un outil token-savior couvre le besoin.
2. **Toujours** `get_change_impact` avant un refactoring.
3. **Toujours** `checkpoint` avant édition non triviale.
4. **Toujours** `find_impacted_test_files` après édition.
5. **Toujours** protocole mémoire 3 couches avant de partir de zéro.

---

# UI / UX & Animations

Voir `AGENTS.md` (importé en début de fichier via `@AGENTS.md`) — section **Skills — workflow design centré sur impeccable** et **Animations — Framer Motion imposé**.
