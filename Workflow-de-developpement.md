# Workflow de developpement

## Branches

Chaque membre de l'equipe travaille sur sa propre branche. Aucun push direct sur `main`.

| Branche | Contributeur |
|---------|--------------|
| `Rayann` | Rayann Sagnon |
| `main` | Fusion apres review mutuelle |

### Creer ou basculer sur une branche

```bash
git checkout main
git pull origin main
git checkout Rayann
```

Si la branche n'existe pas encore en local :

```bash
git checkout -b Rayann
```

## Documentation obligatoire (wiki)

Pour **chaque** session de travail ou modification significative :

1. Mettre a jour le [Journal des modifications](Journal-des-modifications)
2. Ajouter une entree avec : date, branche, auteur, description, fichiers touches
3. Commiter et pousser le wiki :

```bash
cd SIgns.wiki
git add .
git commit -m "docs: description courte du changement"
git push origin master
```

Le wiki est un depot Git separe : `https://github.com/screadman/SIgns.wiki.git`

## Ordre des operations

1. Travailler sur sa branche (`Rayann`, etc.)
2. Documenter sur le wiki
3. Commiter le code sur la branche
4. Ouvrir une pull request vers `main` (quand le travail est pret)

## Regles de redaction (wiki et code)

- Pas d'emojis dans l'interface ni la documentation
- Utiliser des icones (@expo/vector-icons) dans l'app
- Commits clairs, en francais ou anglais selon le contexte de l'equipe
- Pas de contenu genere automatiquement non relu
