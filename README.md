# 🇫🇷 Claude Code — Configuration avancée en français

> Retour d'expérience et patterns réutilisables pour configurer [Claude Code](https://claude.com/claude-code) en usage intensif quotidien : hooks déterministes, mémoire multi-couche, et orchestration multi-agents. Peu de ressources existent en français sur ces sujets — ce repo tente de combler ça.

## 🎯 Pourquoi ce repo

Claude Code devient beaucoup plus fiable quand on arrête de compter sur "l'IA se souvient" et qu'on ajoute une couche déterministe autour : des hooks qui s'exécutent à 100% du temps (contrairement aux instructions en langage naturel, qui sont probabilistes), une mémoire persistante inter-session, et une décomposition claire des rôles entre agents.

Ce repo documente les patterns que j'utilise en production sur mon usage personnel quotidien (business + technique), génériques et anonymisés — aucune donnée personnelle ou business réelle n'est incluse.

## 🧱 1. Hooks déterministes — la fiabilité à 100%

Les instructions dans `CLAUDE.md` sont lues et suivies par le modèle, mais restent probabilistes. Un **hook** (script shell/Node déclenché sur un événement : `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`) s'exécute systématiquement, sans dépendre de l'attention du modèle.

**Pattern "anti-erreurs"** : un hook `UserPromptSubmit` qui injecte un rappel court des règles critiques (format de réponse, garde-fous sécurité) à chaque message, plutôt que d'espérer que le modèle relise un fichier de 300 lignes à chaque tour.

Voir [`hooks-examples/anti-erreurs-pattern.md`](hooks-examples/anti-erreurs-pattern.md) pour un exemple générique commenté.

**Règle d'or** : un hook ne doit *jamais* pouvoir bloquer ou relancer la session en boucle (ex : un hook `Stop` qui redéclenche Claude peut créer une boucle infinie). Toujours tester en environnement isolé avant déploiement.

## 🧠 2. Mémoire multi-couche — persister au-delà d'une session

Claude Code ne garde rien d'une session à l'autre par défaut. Trois couches complémentaires, pas redondantes :

| Couche | Rôle | Quand l'interroger |
|---|---|---|
| **Fiches mémoire structurées** (fichiers Markdown + frontmatter + index) | Faits stables, préférences, décisions passées | Recherche sémantique avant toute tâche sur un sujet connu |
| **Capture automatique de session** | Journal brut de ce qui s'est passé (observations horodatées) | Contexte historique, "qu'est-ce qu'on a déjà tenté ?" |
| **Profil long-terme (agent mémoire dédié)** | Synthèse comportementale/préférences de l'utilisateur, mise à jour en continu | Comprendre le style de communication attendu |

**Principe clé** : chercher AVANT de charger des fichiers entiers. Une recherche sémantique ciblée coûte quelques centaines de tokens ; charger 10 fichiers en entier en coûte des dizaines de milliers.

## 🤖 3. Orchestration multi-agents — déléguer plutôt que tout faire en solo

Pour les tâches complexes (recherche large, revue de code, exécution multi-étapes), déléguer à des agents spécialisés plutôt que de tout faire dans le contexte principal :
- Préserve le contexte principal (l'agent délégué lit/explore dans son propre contexte isolé, ne renvoie que la conclusion)
- Permet le parallélisme réel (plusieurs agents indépendants en simultané)
- Sépare la production de la vérification (jamais s'auto-approuver — un agent "reviewer" distinct challenge le travail avant livraison)

Voir [`hooks-examples/orchestration-pattern.md`](hooks-examples/orchestration-pattern.md).

## 📂 Structure de ce repo

```
claude-code-config-fr/
├── README.md                          # ce fichier
├── hooks-examples/
│   ├── anti-erreurs-pattern.md        # hook UserPromptSubmit générique
│   ├── session-start-pattern.md       # hook SessionStart générique
│   └── orchestration-pattern.md       # pattern de délégation multi-agents
└── LICENSE
```

## ⚠️ Ce que ce repo n'est PAS

- Pas un plugin/package installable clé en main
- Pas une copie de configuration réelle (tout est anonymisé et généralisé)
- Pas affilié à Anthropic — retour d'expérience personnel d'un usage intensif quotidien

## 📜 Licence

MIT — libre d'utilisation, adaptation, réutilisation.
