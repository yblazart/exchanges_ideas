# Instructions de correction — `poc-2/mmr-workflow`

> Écrit par rapport à la maquette précédente : les numéros de ligne sont indicatifs. Avant chaque
> modification, relire le fichier dans son état actuel et vérifier que le constat tient toujours.
> Une étape = un commit, avec sa preuve (pipeline, sortie) notée dans `PLAN.md`.

Ordre recommandé : **A (pipelines bloquées) → B (épuration) → C (documentation)**. A d'abord : l'épuration
supprime une partie des outils de contournement (balai, recréation du jeu d'exemple), qui ne doivent
partir qu'une fois la cause corrigée.

Hors périmètre, volontairement : scope du jeton d'orchestration, couverture du catalogue vmono (mocké dans le POC).

---

## A. Pipelines qui restent « running » sans jamais atteindre un état final

### A0. Ce qu'on observe (MR `lib-d !4`)

`#49912` et `#49929` (tag `api`, donc déclenchées par l'orchestrateur) affichent `Running` depuis 2 jours.
Leurs 3 premiers stages sont verts, mais **le 4e stage a l'icône orange « pause »**. Ce n'est pas le
pictogramme d'un job manuel (engrenage gris) : c'est **`pending`** ou **`waiting_for_resource`**.

Conséquence importante : ces pipelines ne « mentent » pas. **Un de leurs jobs n'a jamais démarré**, donc
GitLab les garde légitimement en cours. `sweep_pipeline_states.py` les range d'ailleurs en `attente`
(un job `pending` n'est pas un état final), et ne les voit donc pas comme un problème. L'hypothèse
« défaut d'instance qui ne recalcule pas le statut » est à **re-vérifier avant toute autre chose**.

### A1. Diagnostic (15 min, à faire en premier)

```bash
API=https://<gitlab>/api/v4 ; P=<id projet lib-d> ; T=$MMR_WORKFLOW_TOKEN
for PL in 49912 49929; do
  curl -s -H "PRIVATE-TOKEN: $T" "$API/projects/$P/pipelines/$PL/jobs?per_page=100" \
    | jq -r '.[] | [.stage,.name,.status,(.tag_list|join(",")),.created_at,.started_at] | @tsv'
  curl -s -H "PRIVATE-TOKEN: $T" "$API/projects/$P/pipelines/$PL/bridges" | jq -r '.[] | [.name,.status] | @tsv'
done
# si un job est waiting_for_resource :
curl -s -H "PRIVATE-TOKEN: $T" "$API/projects/$P/resource_groups" | jq
curl -s -H "PRIVATE-TOKEN: $T" "$API/projects/$P/resource_groups/<key>/upcoming_jobs" | jq
```

Lire aussi dans `ci-templates/templates/maven.yml` les `rules`, `resource_group`, `tags` et `interruptible`
du job du 4e stage (probablement `deploy-snapshot`).

| Statut du job bloqué | Cause probable | Correctif |
|---|---|---|
| `waiting_for_resource` | `resource_group` partagé, ressource jamais libérée (titulaire annulé ou orphelin) | A3 + A2 |
| `pending` sans runner | tag ou runner « protected only » incompatible avec une branche de feature | corriger `tags` du job / config du runner |
| `pending` puis rien | pipeline orpheline jamais annulée, empilée derrière d'autres | A2 |
| tous les jobs finaux, statut `running` | vrai défaut d'instance | garder A5, ouvrir un ticket plateforme |

### A2. L'orchestrateur doit annuler les pipelines qu'il a lancées (certain, indépendant du diagnostic)

Dans la maquette précédente, `scripts/mmr_orchestrate.py` ne fait **aucun appel à `/cancel`**. Les pipelines
déclenchées par `trigger()` (`POST /projects/:id/pipeline`) ne sont pas des pipelines filles : GitLab ne les
annule **jamais** en cascade. Elles restent orphelines dans quatre cas :

1. **timeout** (`results[name]["status"] = "timeout"`) : la pipeline continue de vivre ;
2. **échec d'un maillon** (`if failures: … break`) : les autres pipelines du même niveau, encore dans
   `running`, sont abandonnées ;
3. **exception** dans la boucle (API, réseau) : tout ce qui est dans `running` est abandonné ;
4. **annulation du job orchestrateur** (nouveau cycle → `mmr_workflow_singleton.py` annule l'ancien
   pipeline) : le conteneur est tué et rien n'est nettoyé.

À faire :
- ajouter dans `gitlab_common.py` `cancel_pipeline(project_id, pipeline_id)` → `POST /projects/:id/pipelines/:pid/cancel`
  (ignorer 4xx sur une pipeline déjà finale) ;
- dans `main()`, envelopper la boucle des niveaux dans `try/finally` : dans le `finally`, annuler toutes les
  pipelines encore présentes dans `running`, et marquer `"canceled_by_orchestrator": true` dans le rapport ;
- sur timeout : annuler avant de marquer `timeout` ;
- **pré-nettoyage au démarrage** (traite le cas 4, où rien ne peut s'exécuter à l'annulation) : pour chaque
  `publisher`, lister `GET /projects/:id/pipelines?ref=<branche>&source=api&status=running` (et `pending`,
  `created`, `waiting_for_resource`) et annuler celles qui sont antérieures au début de ce cycle ;
- test unitaire : simuler un timeout et un échec de niveau, vérifier que `cancel` est appelé pour chaque `pid` restant.

### A3. Réduire `resource_group` au seul job qui en a besoin

Dans le `.gitlab-ci.yml` de la maquette précédente, le gabarit `.python` porte
`resource_group: "$MMR_FEATURE_KEY"`, donc **presque tous les jobs** de toutes les pipelines d'une même feature
se sérialisent sur une seule ressource. Deux cycles qui se chevauchent s'attendent mutuellement, job par job.
Un titulaire annulé au mauvais moment laisse les autres en `waiting_for_resource` (comportement GitLab connu).
Le singleton fait déjà la déduplication par feature.

- retirer `resource_group` de `.python` ;
- le garder **uniquement** sur `integration:build-orchestrated` (l'orchestrateur, seul à écrire dans les dépôts
  et dans Nexus) ; `control:mmr-singleton` garde son groupe `-control` ;
- vérifier qu'aucun job de `maven.yml` (côté dépôts filles) n'a de `resource_group` sur `deploy-snapshot` ; s'il y en
  a un, le scoper à `$CI_PIPELINE_ID` ou le supprimer en mode `MMR_ORCHESTRATED`.

### A4. Supprimer la double pipeline sur le dépôt modifié

`HOW_ITS_WORKING.md` §8 : le dépôt modifié a **deux** pipelines par cycle, celle du push et celle de
l'orchestrateur (`api`). Si les deux contiennent un `deploy-snapshot`, elles se concurrencent (ressource,
version publiée).
- dans `maven.yml`, `deploy-snapshot` ne doit s'exécuter sur une branche `feature/…` **que si**
  `$MMR_ORCHESTRATED == "true"` ;
- la pipeline de push d'une branche de feature ne garde que `mmr-child-unit-tests` et `mmr-workflow-event`
  (c'est déjà le cas dans `child-mmr-event.yml` : vérifier que le template n'ajoute rien d'autre) ;
- activer **Auto-cancel redundant pipelines** sur les dépôts filles, et `interruptible: true` sur leurs jobs
  de build et de test (pas sur `deploy-snapshot`).

### A5. `sweep_pipeline_states.py` : deux défauts, puis réduction

1. **Bug probable, vers l.188** : `souder_et_relancer` fait `POST /projects/:id/pipelines/:id` (sans `/cancel`).
   Cette route n'existe pas, donc la « soudure » ne fait rien. Corriger en `…/pipelines/:id/cancel` si c'est
   toujours le cas.
2. **Angle mort** : un job `pending` ou `waiting_for_resource` depuis plus de N heures est classé `attente`
   (« légitime »). C'est précisément le cas observé. Ajouter une catégorie `bloquee` (job non final
   dont le `created_at` dépasse un seuil, 2 h par défaut) et la rapporter.
3. Variable inutilisée : `est_attente_manuelle()` n'est appelée nulle part ; la ligne
   `etat, _, ids = [], demander, None` dans `recenser` est du bruit.
4. **Après A2-A4 et une semaine sans pipeline bloquée** : supprimer le script et son job
   (`control:sweep-pipeline-states`), ainsi que `creer_jeu_exemples.py`, dont la raison d'être est la purge
   de ces pipelines.

### A6. Critère d'acceptation

Jouer 3 cycles qui se chevauchent sur la même feature (3 pushes à 1 min d'intervalle) et un cycle rouge.
Attendu, au bout de `timeout` + 5 min :
`GET /projects/:id/pipelines?status=running` **vide** sur les dépôts filles et sur `mmr-workflow`.
Toutes les pipelines des cycles remplacés sont en `canceled`, et la dernière est en `success` ou `failed`.

---

## B. Épuration : un seul mode, le mode orchestré

Gain estimé : **~2 000 à 2 400 lignes sur ~6 900** (Python + YAML), soit environ un tiers.

### B1. Rendre le mode orchestré unique

- `.gitlab-ci.yml` : supprimer la variable `MMR_MODE` et toutes les règles `if: '$MMR_MODE == "orchestrated"'`
  (`integration:plan-orchestration`, `integration:build-orchestrated`). Au passage, ces règles n'ont **pas de
  `when:`**, ce qui revient à `on_success` : ce n'était pas un bug, mais la suppression clarifie.
- Avant de supprimer : vérifier dans *Settings > CI/CD > Variables* du projet si `MMR_MODE` y est surchargé,
  et le retirer aussi.

### B2. Supprimer le chemin « workarea » (build centralisé)

| À supprimer | Lignes | Remarque |
|---|---|---|
| job `workarea:build-vmono` | ~45 | et les `needs: - job: workarea:build-vmono` (`optional: true`) dans les jobs de signal et de triage |
| `scripts/build_workarea.py` | 317 | utilisé seulement par ce job |
| `scripts/resolve.py` | 747 | ancien résolveur V3, appelé par aucun job |
| `scripts/assert_graph_drift.py` | 124 | test du graphe `carto`, appelé par aucun job |
| `scripts/feature_failure_triage.py` + job `integration:report-failure-triage` | 256 + ~50 | lit `maven-build.log` du build centralisé, qui n'existe plus en mode orchestré. Le rapport d'orchestration donne déjà le dépôt en cause, l'indice et le journal Maven (`mr_note.py`). |
| `tests/` et `testdata/` qui ne couvrent que les fichiers ci-dessus | ? | lancer `grep -rl "resolve\|build_workarea\|assert_graph\|failure_triage" tests/` |

Garder `.mvn-workarea` : `integration:build-orchestrated` l'étend (cache `.m2`, purge `exemple/migration`).
On peut le renommer `.mvn-validation`.

### B3. Retirer les modes de compatibilité de l'orchestrateur

Dans `mmr_orchestrate.py` :
- `--no-local-validation` (retour au comportement du 20/11 : une branche sur chaque membre) : supprimer l'option
  et la branche `if not use_local: publishers, validators = level, []` ;
- `--no-publish` (comportement d'avant le 24/11, « à n'utiliser que pour comparer ») : supprimer ;
- `MMR_LOCAL_VALIDATION` dans `.gitlab-ci.yml` : supprimer.

### B4. Une seule couche HTTP

`gitlab_common.py` existe et 9 scripts l'utilisent. Les autres refont leur propre `urllib`/jeton :
`mmr_orchestrate.py` (`make_call`), `mmr_sources.py` (`download_archive`), `sweep_feature_labels.py`
(`get`/`put_mr`/`delete_label`), `recuperer_rapport.py`, et ceux supprimés en B2/A5. Les faire passer par
`gitlab_common`, en y ajoutant ce qui manque : `cancel_pipeline`, `trigger_pipeline`, `download_archive`,
gestion `--insecure` et CA. Gain ~150-250 lignes, et une seule gestion du certificat interne.

### B5. CI des dépôts filles : 3 fichiers → 1 + 1

- `child-mmr-event-jobs.yml` devient la **seule** définition des deux jobs MMR ;
- `child-mmr-event.yml` fait `include: - local: ci/child-mmr-event-jobs.yml` (un `local` dans un fichier inclus
  se résout dans le dépôt de ce fichier) et n'ajoute que `workflow`, `stages`, la qualité Maven et le `build` ;
- supprimer `child-mmr-event-minimal.yml` (« mode minimal historique ») après avoir vérifié qu'aucun dépôt fille
  ne l'inclut ;
- la ref `poc/mr-gate-validation` et le chemin du projet `mmr-workflow` sont recopiés en dur dans `trigger:`
  alors que `MMR_WORKFLOW_PROJECT`/`MMR_WORKFLOW_BRANCH` existent : utiliser les variables si l'instance les
  accepte dans `trigger:` (à tester), sinon supprimer les variables mortes.

### B6. Petits nettoyages

- `resolve.py` part avec B2 (il contient deux `request_json`) ;
- quand A est réglé, garder un seul balai (`sweep_feature_labels.py`), éventuellement dans `outillage/` hors CI ;
- vérifier que `control:orchestration-unit-tests` ne référence plus de tests supprimés.

---

## C. Documentation : aligner sur la cible réelle

La cible est **ce que fait le code** : un push `feature/<ticket>-<slug>` sur un dépôt fille déclenche
`mmr-workflow` (`trigger: project`), qui découvre les autres dépôts portant la même branche via vmono,
orchestre, puis signale sur les MR filles. La MR de chaque dépôt fille est bloquée par
`mmr-child-integration-gate` (`strategy: depend`).

- `PLAN.md`, bloc **« Point d'architecture du 19/11 »** : remplacer le scénario « le développeur ouvre une MR
  dans `mmr-workflow`, qui crée/synchronise les MR filles avec le label MMR » par le scénario ci-dessus. Noter
  dans le journal, avec la date, que la création des MR filles par le workflow est abandonnée et pourquoi.
- `PLAN.md` : passer P13 en cible unique ; tracer B1-B5 comme étapes de R1 (« purge ») avec leurs preuves ;
  §4 « Dette de connaissance » : marquer la workarea centralisée comme **retirée** (et non plus « en cours »).
- `HOW_ITS_WORKING.md` : déjà sur la bonne cible. Mettre à jour le §8 (double pipeline, corrigée par A4) et le §9
  (retirer ce qui est corrigé), et ajouter un § « Cycle de vie des pipelines déclenchées » qui décrit A2
  (annulation, pré-nettoyage) et A3 (`resource_group`).
- En-tête de `.gitlab-ci.yml` (« Déroulé cible : … 4. workarea Maven ») : le réécrire pour le mode orchestré.
- Supprimer `old/` une fois ces contenus repris (R1).
