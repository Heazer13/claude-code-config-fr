# 🔄 Pattern : hook "SessionStart" (contexte de démarrage)

## Objectif
Réinjecter automatiquement, au tout début d'une nouvelle session, le contexte essentiel qui aurait autrement été perdu : tâches en cours, préférences connues, état d'un mode de travail actif.

## Ce qu'il faut vérifier au démarrage (liste générique)
1. **Tâches incomplètes** : lire un fichier local de todos (`.claude/todos.json` ou équivalent) et signaler s'il en reste en attente.
2. **Contexte prioritaire** : un fichier "notepad" contenant les infos les plus critiques du projet en cours, chargé systématiquement.
3. **État d'un mode de travail persistant** : si un mode d'exécution étendu (ex : boucle autonome) était actif à la fin de la session précédente, le restaurer — ou avertir d'une collision si une autre session travaille déjà sur le même état.
4. **Documentation du projet** : si un fichier de documentation générée existe à la racine, le charger (tronqué à une taille raisonnable pour ne pas saturer le contexte).

## Squelette générique (Node.js)

```js
#!/usr/bin/env node
import { existsSync, readFileSync } from 'fs';
import { join } from 'path';

async function main() {
  const input = JSON.parse(await readStdin());
  const directory = input.cwd || process.cwd();
  const messages = [];

  // 1. Todos incomplets
  const todoPath = join(directory, '.claude', 'todos.json');
  if (existsSync(todoPath)) {
    const todos = JSON.parse(readFileSync(todoPath, 'utf-8'));
    const incomplete = (todos.todos || []).filter(t => t.status !== 'completed');
    if (incomplete.length > 0) {
      messages.push(`[TÂCHES EN ATTENTE] ${incomplete.length} tâche(s) non terminée(s) de la session précédente.`);
    }
  }

  // 2. Contexte prioritaire
  const notepadPath = join(directory, '.notepad.md');
  if (existsSync(notepadPath)) {
    messages.push(`[CONTEXTE PRIORITAIRE]\n${readFileSync(notepadPath, 'utf-8')}`);
  }

  console.log(JSON.stringify({
    continue: true,
    hookSpecificOutput: {
      hookEventName: 'SessionStart',
      additionalContext: messages.join('\n\n')
    }
  }));
}

main();
```

## Garde-fous importants
- **Timeout systématique sur toute lecture de stdin** — un hook qui bloque indéfiniment casse le démarrage de session sur certains environnements (voir les protections timeout dans les implémentations robustes).
- **Fail silently, jamais fail loudly** : si une lecture échoue (fichier corrompu, permission refusée), le hook doit continuer sans bloquer la session (`continue: true` même en cas d'erreur interne), pas planter le démarrage.
- **Ne pas dupliquer un CLAUDE.md déjà chargé** — ce hook complète le contexte statique, il ne doit pas le répéter.
