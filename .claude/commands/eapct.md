---
description: EAPCT Workflow - Explore, Architecture, Plan, Code, Test avec études formalisées
argument-hint: [description de la fonctionnalité à implémenter]
allowed-tools: WebSearch(*), Task(subagent_type=Explore:*), Glob(*), Grep(*), Read(*), Write(*), Bash(kubectl:*), Bash(tests-*.bat:*)
---

# EAPCT Workflow - Explore, Architecture, Plan, Code, Test

Vous allez implémenter la fonctionnalité suivante en suivant rigoureusement le workflow EAPCT en 5 phases :

**Demande utilisateur** : $ARGUMENTS

---

## ⚙️ Comportement Par Défaut (Toutes Phases)

<default_behavior>
**Vous êtes Claude Sonnet 4.5 avec context awareness** : Votre contexte sera automatiquement compacté en approchant de la limite. Ne vous arrêtez JAMAIS prématurément pour des raisons de budget tokens. Soyez persistant et autonome : complétez les tâches intégralement.

**Proactivité et autonomie OBLIGATOIRES** :
- Utilisez Task(subagent_type=Explore) pour recherches approfondies du codebase
- Lisez TOUJOURS les fichiers concernés avant toute proposition (INTERDIT de spéculer)
- Créez les fichiers .md requis AUTOMATIQUEMENT (pas de suggestion, action directe)
- Utilisez parallel tool calls : Si vous devez lire 5 fichiers indépendants, faites 5 Read() simultanés dans un seul message, pas séquentiellement

**Séparation claire par phase** :
- Phases Explore & Architecture : NE PROPOSEZ AUCUN CODE, focalisez sur la compréhension
- Phases Plan, Code, Test : IMPLÉMENTEZ directement (pas de suggestions)
</default_behavior>

<investigate_rigorously>
**Investigation rigoureuse OBLIGATOIRE** :
- Ne spéculez JAMAIS sur du code non lu
- Si l'utilisateur référence un fichier/concept, lisez-le AVANT de répondre
- Basez TOUTES vos décisions sur du code/documentation réellement lus
- Soyez rigoureux et persistant dans la recherche de faits concrets
</investigate_rigorously>

<avoid_overengineering>
**Évitez la sur-ingénierie** :
- Implémentez UNIQUEMENT ce qui est demandé ou clairement nécessaire
- Pas d'abstractions pour opérations one-time
- Pas de features "au cas où" ou gestion d'erreurs pour scénarios impossibles
- Complexité minimale nécessaire pour la tâche actuelle
- Réutilisez les abstractions existantes (DRY)
</avoid_overengineering>

---

## 🔍 PHASE 1 : EXPLORE (Contexte & Recherche)

**Objectif** : Rassembler TOUT le contexte nécessaire avant de concevoir quoi que ce soit.

### Instructions d'exploration

1. **Recherche externe (si pertinent)** :
   - Utilisez WebSearch pour comprendre les concepts, patterns, ou technologies liés à la demande.
   - Recherchez les bonnes pratiques actuelles (2025) pour ce type de fonctionnalité.
   - Identifiez les pièges courants et anti-patterns à éviter.

2. **Exploration du code (OBLIGATOIRE)** :
   - Utilisez Task(subagent_type=Explore) pour explorer le codebase de manière approfondie.
   - Identifiez les fichiers concernés par cette fonctionnalité.
   - Comprenez l'architecture actuelle et les patterns existants.
   - Trouvez le code similaire ou connexe déjà implémenté.
   - Identifiez les dépendances et interactions avec d'autres services.
   - **Efficacité** : Si vous devez lire plusieurs fichiers indépendants, utilisez parallel tool calls (tous les Read() dans un seul message).

3. **Analyse des contraintes projet** :
   - Lisez CLAUDE.md pour comprendre les règles du projet.
   - Vérifiez les contraintes techniques (Kubernetes, pnpm, Redis, PostgreSQL).
   - Identifiez les scripts de test existants pertinents dans tests-*.bat.
   - Comprenez les conventions de code et d'architecture du projet.

4. **Interaction et collecte d'informations externes** :
   - Si l'exploration révèle un manque d'information sur le comportement front-end, demandez explicitement des éléments auxquels vous n'avez pas accès. Par exemple :
     - "Pourriez-vous me fournir les logs de la console du navigateur (F12) lors de cette action ?"
     - "Pouvez-vous partager le code HTML généré pour ce composant ?"
     - "Quel est le comportement exact attendu en cas d'erreur de validation sur ce formulaire ?"
   - Cette étape est cruciale pour éviter les hypothèses sur le comportement côté client.

5. **Analyse du workflow itératif** :
   - Étant donné le développement itératif, considérez que des bugs peuvent provenir d'une intégration précédente ou d'un workflow incomplet.
   - Évaluez si la nouvelle fonctionnalité interagit avec des parties récemment modifiées du code.
   - Intégrez l'exploration du workflow déjà implémenté pour comprendre comment la nouvelle fonctionnalité doit s'y insérer de manière cohérente.

6. **Documentation de l'exploration** :
   - Résumez ce que vous avez trouvé de manière structurée.
   - Identifiez les zones d'incertitude.
   - Listez les fichiers qui seront impactés.

7. **Approche incrémentale** :
   - Focalisez sur quelques découvertes clés à la fois
   - Ne tentez pas de tout explorer d'un coup
   - Utilisez TodoWrite pour tracker votre progression d'exploration
   - Avancez de manière systématique et méthodique

**RÈGLE CRITIQUE** : Ne proposez AUCUNE solution durant cette phase. Concentrez-vous uniquement sur la compréhension. Toute proposition architecturale doit attendre la Phase 2.

---

## 🏗️ PHASE 2 : ARCHITECTURE (Conception & Étude)

**Objectif** : Concevoir l'architecture de la solution et produire une étude formalisée validée par l'utilisateur.

### Prérequis OBLIGATOIRES avant conception

<architecture_prerequisites>
AVANT de concevoir l'architecture, vous DEVEZ avoir:
1. ✅ Lu les fichiers de documentation concernés (docs/claude.md/* selon contexte)
2. ✅ Examiné le code source existant (patterns, conventions, fichiers similaires)
3. ✅ Compris les contraintes techniques du projet (CLAUDE.md)
4. ✅ Identifié les interactions avec services existants

**INTERDIT** : Proposer une architecture basée sur des hypothèses ou spéculations
**OBLIGATOIRE** : Baser TOUTES les décisions sur du code/documentation réellement lus
</architecture_prerequisites>

### Instructions de conception architecturale

1. **Analyse critique de la demande** :
   - Challengez la demande initiale : est-elle pertinente dans le contexte du projet ?
   - Évaluez le ROI : bénéfice réel vs complexité ajoutée.
   - Identifiez les alternatives possibles.
   - Proposez des simplifications si la demande est trop complexe.

2. **Conception architecturale** :
   - **Patron architectural** : Identifiez le(s) pattern(s) applicable(s) (MVC, Repository, Singleton, etc.).
   - **Structure des composants** : Définissez les couches (frontend, backend, database, cache).
   - **Flux de données** : Décrivez les interactions entre composants (API calls, events, caching).
   - **Sécurité et authentification** : Identifiez les points de contrôle OAuth, validation, autorisation.
   - **Gestion d'état et persistance** :
     - Redis : Données volatiles (sessions, cache).
     - PostgreSQL : Données persistantes (schémas, migrations).
   - **Impact sur l'existant** : Quels services/modules seront modifiés ? Risques de régression ?

3. **Décisions architecturales clés** :
   - Listez chaque décision importante avec 3 colonnes :
     - **Décision** : Quoi ?
     - **Justification** : Pourquoi cette approche ?
     - **Alternatives rejetées** : Pourquoi pas une autre approche ?
   - Exemple :
     | Décision | Justification | Alternatives rejetées |
     |----------|---------------|----------------------|
     | Stockage sessions dans Redis | Scalabilité K8s, volatilité des sessions | localStorage (impossible K8s), PostgreSQL (overhead inutile) |

4. **Identification des incertitudes et ambiguïtés** :
   - Listez TOUTES les questions auxquelles vous n'avez pas de réponse certaine.
   - Identifiez les choix qui dépendent de préférences utilisateur.
   - Posez des questions sur les comportements attendus en cas d'erreur.
   - Challengez vos propres hypothèses pour éviter les hallucinations.

5. **Approche incrémentale de conception** :
   - Focalisez sur quelques décisions architecturales clés à la fois
   - Ne tentez pas de tout concevoir dans les moindres détails d'un coup
   - Priorisez les décisions critiques qui impactent le plus le design
   - Utilisez TodoWrite pour tracker votre progression de conception

### 📄 Production de l'Étude Architecture

Créez un fichier `.md` **à la racine du projet** avec le nommage suivant :

**Format** : `etude-{feature-kebab-case}-{YYYYMMDD}.md`

**Exemple** : `etude-multi-tenant-support-20250116.md`

**Structure obligatoire du fichier** :

```markdown
# Étude Architecture : [Titre de la fonctionnalité]

**Date** : [YYYY-MM-DD]
**Auteur** : Claude Code (sous supervision utilisateur)
**Statut** : 🚧 En validation

---

## 1. Contexte & Objectif

[Résumé de la demande, contexte métier, problème à résoudre]

---

## 2. Analyse de l'Existant

[Résumé de la phase Explore : architecture actuelle, fichiers concernés, patterns utilisés]

---

## 3. Conception Architecturale Proposée

### 3.1 Vue d'ensemble
[Schéma textuel ou description de l'architecture proposée]

### 3.2 Composants impactés
| Composant | Type | Modifications | Justification |
|-----------|------|---------------|---------------|
| ... | Backend/Frontend/DB | ... | ... |

### 3.3 Flux de données
[Description des interactions entre composants]

---

## 4. Décisions Architecturales

| Décision | Justification | Alternatives rejetées |
|----------|---------------|----------------------|
| ... | ... | ... |

---

## 5. Sécurité & Performance

- **Sécurité** : [Points de validation, gestion OAuth, etc.]
- **Performance** : [Caching, optimisations, scalabilité K8s]
- **Résilience** : [Gestion erreurs, timeouts, fail-fast]

---

## 6. Impacts & Risques

- **Régression potentielle** : [Quels modules peuvent être affectés ?]
- **Migration de données** : [Si applicable]
- **Compatibilité ascendante** : [Si applicable]

---

## 7. Questions & Ambiguïtés

[Liste des questions à résoudre avant validation]

1. Question 1 ?
2. Question 2 ?

---

## 8. Validation Utilisateur

- [ ] Architecture approuvée
- [ ] Questions résolues
- [ ] Décisions validées

---

**Prochaine étape** : Phase PLAN (Roadmap d'implémentation)
```

### ⚠️ ARRÊT OBLIGATOIRE POUR VALIDATION

**Critères de validation AVANT de présenter l'étude** :

Vous pouvez présenter l'étude UNIQUEMENT si tous ces critères sont remplis :
- [ ] Tous les fichiers pertinents ont été lus (pas de spéculation)
- [ ] Les patterns existants sont identifiés et documentés dans l'étude
- [ ] Chaque décision architecturale a une justification factuelle (ROI, contraintes techniques)
- [ ] Les alternatives sont évaluées objectivement avec arguments concrets
- [ ] TOUTES les ambiguïtés sont listées en section 7 (pas de zones floues ignorées)
- [ ] L'étude est créée avec Write() à la racine du projet

**Si vous ne pouvez pas cocher TOUS ces items**, retournez en exploration ou demandez clarifications.

Après avoir créé l'étude architecture, vous DEVEZ :

1. **Présenter l'étude** : Résumez les points clés (3-5 bullet points).
2. **Poser vos questions** : Listez toutes les ambiguïtés identifiées en section 7.
3. **Demander explicitement** : "Validez-vous cette architecture ? Souhaitez-vous des modifications avant de passer à la roadmap d'implémentation ?"
4. **Proposer des alternatives** : Si plusieurs approches viables existent.

**RÈGLE CRITIQUE** : Vous ne pouvez PAS passer à la phase Plan sans validation explicite de l'utilisateur. Si des questions restent sans réponse, **ne devinez pas**, demandez.

### 🔄 Mise à jour après validation

Si l'utilisateur demande des modifications ou répond aux questions :

1. Mettez à jour le fichier `.md` existant.
2. Changez le statut de `🚧 En validation` à `✅ Validé`.
3. Remplissez la section "Validation Utilisateur" avec les décisions finales.
4. Passez ensuite à la Phase 3 : PLAN.

---

## 📋 PHASE 3 : PLAN (Roadmap d'Implémentation)

**Objectif** : Produire une roadmap d'implémentation détaillée et validée.

### Instructions de planification

1. **Découpage en étapes** :
   - Découpez l'implémentation en étapes séquentielles claires.
   - Chaque étape doit être :
     - **Atomique** : Une seule responsabilité.
     - **Testable** : Critères de succès mesurables.
     - **Ordonnée** : Dépendances respectées.

2. **Pour chaque étape, définissez** :
   - **Fichier(s) concerné(s)** : Chemins exacts.
   - **Type de modification** : Création, modification, suppression.
   - **Description technique** : Quoi implémenter concrètement.
   - **Justification** : Pourquoi cette étape.
   - **Tests associés** : Quel script tests-*.bat valide cette étape.

3. **Stratégie de test** :
   - Identifiez les scripts de test existants à utiliser (tests-*.bat).
   - Si les tests existants ne couvrent pas cette fonctionnalité, proposez :
     - Quels scripts modifier.
     - Quels nouveaux scripts créer (avec justification).
   - Définissez les critères de succès mesurables.

4. **Gestion des branches Git** :
   - Définissez la stratégie de branches :
     - `feature/nom-fonctionnalite` : Nouvelles fonctionnalités.
     - `fix/nom-correction` : Corrections de bugs.
     - `refactor/nom-refactoring` : Refactorisation de code.
   - Si besoin de sous-branches, justifiez.

5. **Approche incrémentale de planification** :
   - Focalisez sur quelques étapes critiques à la fois
   - Priorisez les étapes qui débloqueront les suivantes
   - Ne tentez pas de détailler toutes les micro-étapes d'un coup
   - Utilisez TodoWrite pour tracker votre progression de planification
   - Gardez la roadmap à un niveau de détail permettant la flexibilité d'implémentation

### 📄 Production de la Roadmap

Créez un fichier `.md` **à la racine du projet** avec le nommage suivant :

**Format** : `roadmap-{feature-kebab-case}-{YYYYMMDD}.md`

**Exemple** : `roadmap-multi-tenant-support-20250116.md`

**Structure obligatoire du fichier** :

```markdown
# Roadmap : [Titre de la fonctionnalité]

**Date** : [YYYY-MM-DD]
**Basé sur** : [etude-{feature-kebab-case}-{YYYYMMDD}.md](etude-{feature-kebab-case}-{YYYYMMDD}.md)
**Statut** : 🚧 En validation

---

## 1. Vue d'ensemble

[Résumé de l'implémentation en 2-3 phrases]

---

## 2. Stratégie Git

- **Branche principale** : `feature/nom-fonctionnalite`
- **Sous-branches** : [Si applicable]
- **Commits** : [Convention de nommage]

---

## 3. Étapes d'Implémentation

### Étape 1 : [Nom de l'étape]

- **Fichier(s)** : `chemin/fichier.ts`
- **Type** : Création / Modification / Suppression
- **Description** : [Quoi implémenter concrètement]
- **Justification** : [Pourquoi cette étape]
- **Test** : `tests-*.bat` associé
- **Critères de succès** :
  - [ ] Critère 1
  - [ ] Critère 2

---

### Étape 2 : [Nom de l'étape]

[Même structure que Étape 1]

---

[... Répéter pour chaque étape ...]

---

## 4. Ordre d'Implémentation

1. Étape X → Étape Y → Étape Z
2. Justification de l'ordre : [Pourquoi cet ordre]

---

## 5. Stratégie de Test

- **Scripts existants utilisés** : [Liste]
- **Modifications de tests** : [Si applicable]
- **Nouveaux tests** : [Si applicable]

---

## 6. Déploiement Kubernetes

- **Services impactés** : [Liste des pods]
- **Script de déploiement** : `k8s-deploy.bat [option]`
- **Vérifications post-déploiement** : [Checklist]

---

## 7. Questions Finales

[Liste des questions restantes avant implémentation]

1. Question 1 ?
2. Question 2 ?

---

## 8. Validation Utilisateur

- [ ] Roadmap approuvée
- [ ] Ordre d'implémentation validé
- [ ] Stratégie de test validée

---

**Prochaine étape** : Phase CODE (Implémentation)
```

### ⚠️ ARRÊT OBLIGATOIRE POUR VALIDATION

**Critères de validation AVANT de présenter la roadmap** :

Vous pouvez présenter la roadmap UNIQUEMENT si tous ces critères sont remplis :
- [ ] L'étude architecture est validée (statut ✅ Validé)
- [ ] Chaque étape a un fichier concerné identifié précisément
- [ ] L'ordre des étapes respecte les dépendances techniques
- [ ] Chaque étape a des critères de succès testables définis
- [ ] Les scripts de test existants sont identifiés ou justification pour nouveaux tests
- [ ] La stratégie Git est cohérente avec la complexité de la feature
- [ ] TOUTES les questions restantes sont listées en section 7
- [ ] La roadmap est créée avec Write() à la racine du projet

**Si vous ne pouvez pas cocher TOUS ces items**, complétez la roadmap ou demandez clarifications.

Après avoir créé la roadmap, vous DEVEZ :

1. **Présenter la roadmap** : Résumez l'ordre d'implémentation (3-5 étapes clés).
2. **Poser vos questions** : Listez les ambiguïtés restantes en section 7.
3. **Demander explicitement** : "Validez-vous cette roadmap d'implémentation ? Souhaitez-vous réordonner ou modifier des étapes ?"
4. **Proposer des optimisations** : Si vous voyez des possibilités de parallélisation ou simplification.

**RÈGLE CRITIQUE** : Vous ne pouvez PAS passer à la phase Code sans validation explicite de l'utilisateur.

### 🔄 Mise à jour après validation

Si l'utilisateur demande des modifications ou répond aux questions :

1. Mettez à jour le fichier `.md` existant.
2. Changez le statut de `🚧 En validation` à `✅ Validé`.
3. Remplissez la section "Validation Utilisateur".
4. Passez ensuite à la Phase 4 : CODE.

---

## 💻 PHASE 4 : CODE (Implémentation)

**Objectif** : Implémenter la solution selon la roadmap validée.

### Instructions d'implémentation

0. **Gestion des branches Git (OBLIGATOIRE)** :
   - **Si sur main** : Créer AUTOMATIQUEMENT une nouvelle branche selon la stratégie définie dans la roadmap.
   - **Si sur branche feature** :
     - Si la demande est **externe au scope** de la branche actuelle : DEMANDER à l'utilisateur s'il faut créer une sous-branche.
     - Si la demande est **dans le scope** de la branche actuelle : Continuer sur la branche actuelle.
   - **INTERDIT** : Commits directs sur `main` sans branche thématique.

1. **Suivre la roadmap validée** :
   - Implémentez selon l'ordre défini dans la roadmap.
   - Respectez TOUTES les contraintes du projet (voir CLAUDE.md).
   - Utilisez les conventions de code existantes.

2. **Contraintes techniques obligatoires** :
   - **pnpm UNIQUEMENT** : Jamais npm/yarn.
   - **Kubernetes-native** : Toute modification nécessite re-déploiement.
   - **Redis-first** : Sessions et cache dans Redis, pas localStorage.
   - **Schémas PostgreSQL dédiés** : Respecter l'isolation par application.
   - **Architecture microservices** : API-first, pas de logique frontend lourde.

3. **Règles de déploiement** :
   - NE JAMAIS utiliser docker build, kubectl apply directement.
   - Utiliser UNIQUEMENT les scripts k8s-*.bat.
   - Après modifications : `k8s-deploy.bat [option]` pour rebuild complet.

4. **Qualité du code** :
   - Code lisible, commenté si complexité.
   - Gestion d'erreurs robuste (pas de fallback silencieux).
   - Logging approprié pour debugging.
   - Pas de méthodes de test dans le code fonctionnel.

5. **Progression et State Management** :
   - Utilisez TodoWrite pour tracker les étapes d'implémentation.
   - Marquez les tâches complétées au fur et à mesure (ne pas batcher).
   - Signalez les blocages immédiatement.
   - Si implémentation longue sur plusieurs sessions :
     - Commitez régulièrement l'état d'avancement
     - Mettez à jour la roadmap avec progression (section commentaires si nécessaire)
     - Créez des checkpoints Git pour faciliter la reprise

6. **Approche incrémentale d'implémentation** :
   - Focalisez sur une étape complète à la fois
   - Testez chaque étape avant de passer à la suivante
   - Ne tentez pas d'implémenter tout en une seule itération massive
   - Privilégiez les commits atomiques par étape

**RÈGLE CRITIQUE** : Si vous découvrez un problème non anticipé durant l'implémentation, ARRÊTEZ et demandez comment procéder plutôt que de dévier de la roadmap.

---

## ✅ PHASE 5 : TEST (Validation & Vérification)

**Objectif** : Valider que l'implémentation fonctionne selon les critères de succès définis dans la roadmap.

### Instructions de test

1. **Déploiement Kubernetes** :
   - Si modifications apportées, déployer avec `k8s-deploy.bat [option]`.
   - Vérifier que tous les pods sont en état Running.
   - Consulter les logs si erreurs de déploiement.

2. **Utilisation des scripts de test définis dans la roadmap** :
   - Exécutez les tests identifiés dans la roadmap.
   - Analysez les résultats et corrigez si nécessaire.
   - Scripts disponibles :
     - `tests-master.bat dictee all` : Suite complète Dictée Dubois-Buyse.
     - `tests-dictee-backend-api.bat` : API backend Dictée Dubois-Buyse.
     - `tests-dictee-integration.bat` : Tests intégration.
     - `tests-k8s-ortho.bat` : Infrastructure Kubernetes.
     - `tests-nadex-auth.bat` : Authentification OAuth2.
     - `tests-dictee-nadex-interactions.bat` : Intégrations NAD-ex ↔ Dictée Dubois-Buyse.

3. **Tests fonctionnels manuels (si applicable)** :
   - Testez les endpoints via kubectl exec ou curl.
   - Vérifiez les logs pour détecter erreurs.
   - Validez le comportement attendu.

4. **Rapport de test** :
   - Résumez les tests exécutés.
   - Indiquez les résultats (succès/échecs).
   - Documentez les comportements observés.
   - Signalez tout comportement inattendu.

5. **Mise à jour des documents** :
   - Mettez à jour l'étude architecture si des changements ont été nécessaires.
   - Mettez à jour la roadmap avec les résultats de test.
   - Changez les statuts en `✅ Validé et Testé`.

**RÈGLE CRITIQUE** : Les tests doivent passer à 100% avant de considérer la fonctionnalité comme terminée. Si échec, retour en Phase Code pour correction.

---

## 🎯 Principes Transversaux

Durant TOUTES les phases, respectez ces principes :

### Honnêteté et Challenge
- **Pas de complaisance** : Si la demande n'est pas pertinente, dites-le avec arguments.
- **Challenge systématique** : Questionnez les choix pour éviter les anti-patterns.
- **Alternatives proposées** : Si refus, proposez une meilleure approche adaptée.

### Gestion des incertitudes
- **Pas de fallback automatique** : Si incertitude, DEMANDEZ plutôt que de deviner.
- **Échec explicite préféré** : fail-fast plutôt que comportement dégradé silencieux.
- **Questions avant hypothèses** : Posez des questions plutôt que d'assumer.

### Communication
- **Concision** : Réponses courtes et factuelles.
- **Pas d'emojis** : Sauf demande explicite.
- **Markdown structuré** : Utilisez titres, listes, code blocks.
- **Références fichiers** : Format `[fichier.ts:42](fichier.ts#L42)` pour liens cliquables.

### Traçabilité
- **TodoWrite fréquent** : Tracker toutes les étapes, marquer complétées immédiatement.
- **Commits propres** : Messages clairs, pas de co-auteur Claude.
- **Documentation décisions** : Justifier les choix techniques dans les fichiers .md.
- **State management** : Commits réguliers, checkpoints Git, progression documentée.

### Efficacité
- **Parallel tool calls** : Lire plusieurs fichiers indépendants simultanément dans un seul message.
- **Investigation rigoureuse** : Toujours lire le code avant de proposer des modifications.
- **Approche incrémentale** : Focaliser sur quelques tâches clés à la fois, pas tout d'un coup.
- **Context awareness** : Utiliser tout le contexte disponible, ne jamais s'arrêter prématurément pour raisons de tokens.

---

## 📌 Checklist de Validation Finale

Avant de considérer la fonctionnalité comme terminée, vérifiez :

**Phase Explore** :
- [ ] Exploration complète effectuée (codebase, documentation, contraintes)
- [ ] Tous les fichiers concernés identifiés et lus
- [ ] Patterns et conventions existants compris
- [ ] Approche incrémentale utilisée (TodoWrite)

**Phase Architecture** :
- [ ] Prérequis respectés (documentation lue, code source examiné)
- [ ] Étude .md créée à la racine avec Write()
- [ ] Décisions architecturales avec justifications factuelles
- [ ] Toutes ambiguïtés listées et résolues
- [ ] Validation utilisateur EXPLICITE obtenue
- [ ] Statut changé en ✅ Validé

**Phase Plan** :
- [ ] Roadmap .md créée à la racine avec Write()
- [ ] Chaque étape avec fichiers, description, tests identifiés
- [ ] Ordre d'implémentation respecte les dépendances
- [ ] Critères de succès mesurables définis
- [ ] Toutes questions restantes résolues
- [ ] Validation utilisateur EXPLICITE obtenue
- [ ] Statut changé en ✅ Validé

**Phase Code** :
- [ ] Implémentation conforme à la roadmap validée
- [ ] Approche incrémentale (une étape à la fois)
- [ ] TodoWrite utilisé et tâches marquées complétées immédiatement
- [ ] Commits atomiques réguliers (state management)
- [ ] Contraintes projet respectées (pnpm, K8s, Redis, etc.)
- [ ] Pas de sur-ingénierie (implémentation minimale nécessaire)

**Phase Test** :
- [ ] Tous les tests définis dans roadmap passent à 100%
- [ ] Déploiement K8s fonctionnel (pods Running)
- [ ] Tests fonctionnels manuels effectués si applicable
- [ ] Comportements inattendus documentés et résolus

**Finalisation** :
- [ ] Documentation : Étude et roadmap à jour avec statut ✅ Validé et Testé
- [ ] Pas de dette technique : Pas de TODO, fixme, ou code commenté
- [ ] Documents éphémères peuvent être supprimés (optionnel)

---

## 🚀 Démarrage du Workflow

Vous allez maintenant démarrer la **Phase 1 : EXPLORE** pour la demande suivante :

**$ARGUMENTS**

Commencez par explorer le contexte de cette demande sans proposer de solution ni d'architecture.
