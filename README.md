# TP StreamBank

Ce notebook corrige le TP **Générateurs, itération et apprentissage**. Il montre comment lire un CSV ligne par ligne, regrouper les transactions en lots, entraîner un modèle de détection de fraude avec `partial_fit` et filtrer les lignes pendant la lecture. Le rapport demandé en fin de TP se trouve dans le notebook.

| Fichier | Contenu |
| --- | --- |
| `TP_StreamBank.ipynb` | Corrigé commenté, exemples et résultats d’exécution |
| `requirements.txt` | Bibliothèques Python et outils Jupyter à installer |
| `README.md` | Guide d’installation et d’exécution |

## Installation et lancement

Utilise **Python 3.11 ou plus récent**. Ouvre un terminal dans le dossier qui contient le notebook, puis exécute les commandes ci-dessous. L’environnement `.venv` garde les bibliothèques de ce TP dans le dossier du projet.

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

## Exécuter le TP

1. Dans JupyterLab, sélectionne le noyau **Python 3** si Jupyter te le demande.
2. Choisis **Run → Run All Cells** pour exécuter le notebook du début à la fin. Tu peux aussi avancer cellule par cellule avec **Maj + Entrée**.
3. La première cellule de code crée ou réécrit `massive_transactions.csv` dans le dossier du notebook. Prévois environ **200 Mo** pour les 500 000 transactions simulées.
4. L’entraînement affiche **3 époques**, chacune avec **500 000 transactions en 489 lots**. Le dernier lot de chaque époque contient 288 transactions. La démonstration du filtre conserve ensuite 2 des 4 lignes du petit fichier de test.
