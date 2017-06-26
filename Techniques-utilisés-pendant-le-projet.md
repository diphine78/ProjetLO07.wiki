# Les techniques pour la Fonctionnalité 1 (collecte des informations sur des cursus via des formulaires) : 
1. nouveau profil : formulaire, méthode "get" pour transférer les "input"(text, sélect,radio) variables.
2. nouveau cursus : formulaire dynamique avec JavaScript("onclick" -> "ajouteLigne()" fonction).
3. utiliser "mysqli" fonction pour faire lien entre PHP et MySQL (connexion, insertion)
4. Amazon Web Service : Héberger notre site et la base de données correspondant sur le Cloud serveur.
5. utiliser MySQLWorkbench pour gérer la base de données.

# Les techniques pour la Fonctionnalité 2 (visualisation des informations des cursus) : 
1. utiliser "mysqli" fonction pour faire lien entre PHP et MySQL (connexion, sélection)
2. utiliser la fonction "fetch_assoc()" pour récupérer chaque ligne de requête et après la transférer dans une array.
3. utiliser le boucle "While" dans le PHP pour créer des tableaux dynamiques.

# Les techniques pour la Fonctionnalité 3 (conformité des cursus via la description de règlements) : 
1. utiliser "document.getElementById("*").innerHTML" dans le JavaScript pour récupérer les éléments dans les tableaux d'affichage.
2. utiliser la fonction "parseInt" pour transférer les HTML qu'on a récupérés dans les chiffres (pour faire le calcul).
3. utiliser la fonction "window.alert()" dans le JavaScript pour afficher les messages.

# Les techniques pour la Fonctionnalité 5 (Export et import de cursus via des fichiers CSV) : 
1. [import] utiliser le formulaire de type "enctype="multipart/form-data" pour upload les fichiers.
2. [import] utiliser $_FILES[*.csv] pour récupérer le fichier.
3. [import] utiliser la fonction "file_get_contents" pour lire le contenue de fichier.
4. [import] utiliser la fonction "preg_split" dans PHP pour diviser la chaîne de caractère par une expression régulière. 
5. [export] utiliser la fonction "fputcsv" pour écrire les données dans un fichier CSV.
6. [export] utiliser "header('Content-Disposition: attachment; filename=NOM_Prenom.csv;')" pour rendre le navigateur télécharger le fichier CSV automatiquement. 
7. [export] utiliser la fonction "fpassthru" pour affiche le reste des données dans le fichier CSV.