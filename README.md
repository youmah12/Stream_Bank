# StreamBank · Détection de fraude par lots

Comment entraîner un modèle de détection de fraude lorsqu’un fichier de transactions de **50 Go** doit être traité sur un serveur disposant de **8 Go de RAM** ? Ce TP de programmation Python reproduit le problème à plus petite échelle avec **500 000 transactions synthétiques**. Le modèle apprend au fil de la lecture du CSV, par lots de **1 024 lignes**.

[Lire le notebook corrigé](TP_StreamBank.ipynb) · [Lire le rapport de la partie 5](rapport.md) · [Consulter les dépendances](requirements.txt)

## Suivre une transaction, de la lecture à l’entraînement

1. **Lire une ligne.** `stream_csv` ouvre le CSV, saute l’en-tête et fournit à chaque `yield` les 20 caractéristiques d’une transaction et sa cible (0 pour normal, 1 pour fraude).
2. **Former un lot.** `batch_generator` assemble les lignes lues en deux tableaux NumPy. À la fin du fichier, il transmet aussi le lot incomplet.
3. **Mettre à jour le modèle.** `StandardScaler.partial_fit` actualise les statistiques de normalisation. Le lot transformé sert ensuite à mettre à jour le `SGDClassifier` avec `partial_fit`. Un nouveau parcours du fichier commence à chaque époque.
4. **Ajouter un filtre.** La variante filtrée retire les lignes dont `feat_0` vaut zéro avant la formation des lots. Le notebook vérifie son comportement sur quatre transactions, dont deux sont écartées.

La partie 5 du notebook explique l’effet de `yield` sur la mémoire, l’influence de l’ordre des données sur la convergence et l’évolution de la normalisation au fil des lots.

## Ce que l’exécution affiche

```text
Époque 1 : 500,000 lignes dans 489 lots.
Époque 2 : 500,000 lignes dans 489 lots.
Époque 3 : 500,000 lignes dans 489 lots.
```

Chaque époque traite **488 lots complets** et **un dernier lot de 288 lignes**. Le notebook vérifie que toutes les lignes sont prises en compte. L’exemple de prédiction illustre l’usage du modèle sur une transaction déjà vue pendant l’entraînement.

## Refaire le TP sur son ordinateur

Avec **Python 3.11 ou plus récent**, récupère le dépôt. Si tu as déjà les fichiers sur ton ordinateur, ouvre directement le dossier qui contient le notebook.

```bash
git clone https://github.com/youmah12/Stream_Bank.git
cd Stream_Bank
```

### Linux ou macOS

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab TP_StreamBank.ipynb
```

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab TP_StreamBank.ipynb
```

Dans JupyterLab, choisis le noyau **Python 3**, puis **Run → Run All Cells**. La première cellule crée `massive_transactions.csv` dans le dossier du notebook. Prévois environ **200 Mo** pour ce fichier.
