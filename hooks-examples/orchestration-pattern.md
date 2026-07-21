# 🤖 Pattern : orchestration multi-agents (déléguer plutôt que tout faire en solo)

## Objectif
Décomposer une tâche complexe en sous-tâches confiées à des agents spécialisés, plutôt que de tout traiter dans le contexte principal — pour préserver ce contexte et permettre le parallélisme réel.

## Quand déléguer (et quand ne pas le faire)
| Situation | Décision |
|---|---|
| Lecture de plus de ~10 fichiers pour comprendre un sujet | Déléguer à un agent d'exploration en lecture seule |
| Tâche triviale (< 3 actions, fichier déjà identifié) | Traiter directement, la délégation ajoute de la latence sans bénéfice |
| Production d'un livrable important (plan, stratégie, code critique) | Séparer la passe de production et la passe de revue — jamais le même agent qui produit ET s'auto-approuve |
| Recherche large (web, codebase) où la cible n'est pas connue à l'avance | Déléguer, pour ne pas polluer le contexte principal avec des résultats intermédiaires |

## Principe de séparation production/vérification
Un agent qui produit un livrable ne doit jamais être celui qui le valide. Pattern minimal :

1. **Agent producteur** : génère le plan/code/contenu.
2. **Agent contradicteur/vérificateur** (contexte séparé, ne voit que le livrable + les critères) : cherche activement les failles, incohérences, angles morts.
3. **Synthèse** : le contenu final intègre les corrections identifiées, avec transparence sur ce qui a changé.

## Exemple de structure de prompt pour un agent délégué

```
Contexte : [ce que l'agent a besoin de savoir, sans supposer qu'il a vu la conversation précédente]
Ce qui a déjà été exploré/écarté : [éviter de refaire un travail déjà fait]
Mission précise : [tâche unique et bornée]
Format de retour attendu : [conclusion synthétique, pas un dump brut]
```

## Erreur fréquente à éviter
Lancer une cascade de dizaines d'agents pour une tâche qui n'en nécessite que 2-3 — ça consomme du budget (tokens/coût) sans gain proportionnel de qualité. Adapter le nombre d'agents à la taille réelle du problème : une question ciblée → 1 agent ; un audit large → un pool plus important avec vérification croisée.
