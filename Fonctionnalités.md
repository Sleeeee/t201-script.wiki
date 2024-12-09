## Génération/Suppression de données
Le programme permet de générer des fichiers CSV pour simuler des données réelles qui seront traitées. Chaque fichier représente un département (ville) de l'entreprise, et chaque ligne de données représente un produit avec des informations sur son ID, son fournisseur, son pays d'origine, sa marque, sa quantité en stock et son prix unitaire.
Il est possible de paramétrer le nombre de fichiers et de lignes générés.

Le programme donne également à l'utilisateur la possibilité de supprimer le contenu du répertoire dédié.

## Consolidation des données
Le script parcourt l'ensemble des fichiers CSV du répertoire dédié et assemble les données en un seul set de données tout en conservant un format de données unique.

## Récupération de données
Il est possible de récupérer les données de manière flexible : 
- Filtrage : permet de limiter les données récupérées aux lignes correspondant à la demande (clé opérateur valeur, par exemple Stock >= 680). Plusieurs filtres consécutifs sont possibles.
- Tri : ordonne les lignes selon la propriété demandée, en ordre ascendant ou descendant.
- Colonnes : récupère uniquement les colonnes spécifiées (toutes si aucune précisée).

Ces données sont simplement affichées dans le terminal.

## Génération de statistiques
Chaque requête est accompagnée de ses statistiques. Parmi toutes les colonnes, celles dont les valeurs sont numériques reçoivent des statistiques du minimum/maximum, de la moyenne, du nombre de valeurs identiques et d'un total. Les colonnes textuelles comptent simplement le nombre d'occurences de leurs valeurs.

Ces statistiques sont également affichées dans le terminal.

## Export des données
Après chaque requête, l'utilisateur peut décider d'exporter les résultats de sa requête au format JSON, en incluant ou non les statistiques.

## Validation des entrées
Chaque commande entrée est suivie d'un message de confirmation afin de limiter les problèmes liés à des erreurs d'entrée.