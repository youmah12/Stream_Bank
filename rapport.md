# TP StreamBank — Partie 5 · Analyse et rapport

## 1. Mémoire · Pourquoi utiliser `yield` ?

Une liste contenant toutes les transactions occupe une mémoire proportionnelle à leur nombre. Si le fichier double, le nombre de lignes conservées double aussi. Construire cette liste avant l’apprentissage empêcherait de traiter un CSV de 50 Go avec 8 Go de RAM.

Avec `yield`, la lecture fournit les transactions à la demande. Le batcher garde au plus un lot de lignes en attente. Pendant l’entraînement, plusieurs représentations temporaires de ce lot peuvent coexister (les listes, les tableaux NumPy et le tableau mis à l’échelle). Avec une taille de lot fixée, la mémoire utilisée pour les données reste proportionnelle à la taille du lot multipliée par le nombre de caractéristiques. L’entraînement peut démarrer dès le premier lot.

## 2. Performance · La convergence est-elle identique ?

Elle peut être comparable, mais elle dépend des réglages et de l’ordre des exemples. Chaque appel à `partial_fit` effectue un passage sur le lot. Les lots arrivent dans l’ordre du fichier et cet ordre se répète à chaque époque. Un fichier trié par date ou par cible peut donc exposer le modèle à de longues séries d’exemples semblables. Un entraînement en mémoire avec `fit` peut mélanger les exemples à l’échelle du dataset et appliquer ses propres critères d’arrêt. Ici, le nombre d’époques est fixé explicitement.

Le taux d’apprentissage détermine l’amplitude des mises à jour. S’il est trop élevé, les mises à jour peuvent faire osciller la solution. S’il est trop faible, trois époques peuvent être insuffisantes. Les statistiques de normalisation évoluent également entre les lots. Le nombre de lignes traitées confirme que l’entraînement a parcouru le fichier. Pour comparer la qualité de deux modèles, il faudrait les évaluer sur le même jeu de test indépendant avec, par exemple, la précision et le rappel de la classe fraude.

## 3. Mise à l’échelle · MinMaxScaler et StandardScaler

Sur un flux infini, les minimums et maximums définitifs sont inconnus. Un `MinMaxScaler` ajusté sur un premier échantillon peut produire ensuite des valeurs hors de l’intervalle [0, 1] si des valeurs inédites sortent de la plage observée. Même avec une mise à jour incrémentale, une valeur extrême peut changer l’échelle et comprimer les valeurs ordinaires calculées ensuite.

Avec `StandardScaler.partial_fit`, la moyenne et la variance correspondent aux observations déjà reçues, à l’arrondi numérique près. L’approximation porte sur l’échelle qu’on aurait obtenue avec toutes les données dès le départ. Par exemple, le premier lot est transformé avec des statistiques calculées uniquement sur lui. Plus tard, les statistiques incorporent davantage de lignes, mais les anciens lots ne sont pas retransformés rétroactivement. On peut ainsi apprendre au fil de l’eau, avec une échelle qui évolue si la distribution des transactions change.
