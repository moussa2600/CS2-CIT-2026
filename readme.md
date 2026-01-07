
# Choix aléatoire en Python

Ce dépôt contient un exemple très simple en **Python** montrant comment sélectionner une valeur aléatoire dans une liste à l’aide du module standard `random`.

## 📄 Description

Le script choisit au hasard un nombre parmi une liste prédéfinie, puis l’affiche dans la console.

Cela peut servir d’introduction :

* à l’utilisation du module `random`
* aux listes en Python
* à l’exécution d’un script Python basique

## 🧠 Fonctionnement

1. Le module `random` est importé.
2. La fonction `random.choice()` sélectionne un élément au hasard dans une liste.
3. La valeur choisie est stockée dans une variable.
4. La valeur est affichée avec `print()`.

## 🧪 Code source

```python
import random

x = random.choice([1, 32, 87, 8, 2])

print(x)
```

## ▶️ Exécution

Assurez-vous d’avoir Python installé (version 3.x recommandée), puis exécutez :

```bash
python main.py
```

À chaque exécution, un nombre différent peut être affiché.

## 📦 Dépendances

* Aucune dépendance externe
* Utilise uniquement la bibliothèque standard Python

## 📌 Remarque

Le résultat est **non déterministe** : le nombre affiché change à chaque exécution du programme.

## 📜 Licence

Projet libre d’utilisation à des fins éducatives ou personnelles.
