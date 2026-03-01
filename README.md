# TP 3.3 – Stash

Mettre de côté des modifications avec `git stash`.

## Tâches

1. Modifier `index.html` et `style.css` **sans commiter** (ajouter du texte/CSS)
2. Vérifier `git status` (fichiers modifiés)
3. Exécuter `git stash push -m "WIP: working on homepage"`
4. Vérifier que le working directory est propre (`git status`)
5. Créer une branche `hotfix/critical`, y ajouter `fix.txt`, commiter, retourner sur `main`
6. Restaurer les modifications avec `git stash pop`
7. Bonus : `git stash list`, `git stash apply stash@{n}`, `git stash drop`

## Commandes utiles

```bash
git stash                          # mettre de côté
git stash push -m "message"        # avec message
git stash list                     # lister les stashes
git stash pop                      # restaurer et supprimer
git stash apply stash@{0}          # restaurer sans supprimer
git stash drop stash@{0}           # supprimer un stash
git stash clear                    # tout supprimer
```
