# 🚨 Pattern : hook "anti-erreurs" (UserPromptSubmit)

## Objectif
Injecter un rappel court et ciblé des règles critiques à CHAQUE message utilisateur, plutôt que de compter sur le modèle pour relire un long fichier de règles de son propre chef.

## Pourquoi ça marche mieux qu'un simple CLAUDE.md
- Un fichier `CLAUDE.md` de 300 lignes est lu au démarrage de session, mais son influence s'estompe au fil d'une longue conversation (dilution du contexte).
- Un hook `UserPromptSubmit` s'exécute à 100% du temps, sur CHAQUE message — la règle est donc rappelée au bon moment, pas juste une fois en début de session.
- Le rappel doit rester COURT (quelques lignes ciblées sur le message en cours), pas un copier-coller du fichier complet — sinon on recrée le problème de dilution.

## Squelette générique (Node.js)

```js
#!/usr/bin/env node
// Hook UserPromptSubmit — reçoit le prompt de l'utilisateur sur stdin (JSON)
// et retourne un rappel contextuel court sur stdout.

import { readFileSync } from 'fs';

async function main() {
  const input = JSON.parse(await readStdin());
  const userPrompt = input.prompt || '';

  const reminders = [];

  // Exemple : rappeler une règle de format si le message semble être une question
  if (/\?$/.test(userPrompt.trim())) {
    reminders.push("Rappel : privilégier les questions structurées (widget) plutôt que du texte libre.");
  }

  // Exemple : rappeler une règle de vérification si le message mentionne une affirmation
  if (/j'ai (fait|corrigé|testé)/i.test(userPrompt)) {
    reminders.push("Rappel : vérifier avant d'affirmer qu'une tâche est terminée (Confiant ≠ Vérifié).");
  }

  if (reminders.length > 0) {
    console.log(JSON.stringify({
      continue: true,
      hookSpecificOutput: {
        hookEventName: 'UserPromptSubmit',
        additionalContext: reminders.join('\n')
      }
    }));
  } else {
    console.log(JSON.stringify({ continue: true }));
  }
}

main();
```

## Principe de conception
- **Conditionnel, pas systématique** : ne pousser un rappel QUE quand le contexte du message le justifie, sinon le hook devient du bruit ignoré.
- **Déterministe** : la détection (regex, mots-clés) doit être simple et prévisible — pas besoin d'appeler un LLM dans le hook lui-même pour ce niveau de règle.
- **Jamais bloquant** : ce hook doit toujours retourner `continue: true`. Un hook qui bloque la conversation sur un faux positif casse l'expérience.
