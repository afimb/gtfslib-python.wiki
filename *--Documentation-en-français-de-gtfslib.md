# Introduction
Gtfslib est une bibliothèque permettant de lire et traiter des données d'offre planifiée de transport public au format GTFS, notamment pour calculer des indicateurs.

[L'AFIMB](http://www.developpement-durable.gouv.fr/-Agence-francaise-pour-l-) est maitre d’oeuvre de la politique de l’état en matière d’ouverture des données de transport, [inscrite dans la loi](https://www.legifrance.gouv.fr/affichTexteArticle.do?idArticle=JORFARTI000030978647&cidTexte=LEGITEXT000030981713&categorieLien=id) depuis août 2015, et souhaite accompagner le mouvement d’ouverture des données de Transport Collectif qui va s’accélérer dans les mois qui viennent.

Le format de publication de données de TC le plus utilisé pour l’open data est [le format GTFS](http://www.normes-donnees-tc.org/format-dechange/donnees-theoriques/gtfs-correspondance-avec-neptune-et-autres-normes/).
Le langage le plus répandu parmi les acteurs réalisant des études de transport et d’analyse territoriale (qui sont les utilisateurs visés en priorité) est sans doute [le langage Python](https://www.python.org/).

L’AFIMB souhaite favoriser l’émergence d’une communauté d’acteurs contribuant à l’amélioration d’outils librement réutilisables facilitant l’accès à la donnée de transport collectif et a lancé une consultation visant à une librairie python permettant de visualiser et calculer des indicateurs à partir de données de transport collectif au format GTFS, diffusée sous licence open source et conçue pour être facilement extensible.

[Le CEREMA](http://www.territoires-ville.cerema.fr/information-multimodale-r213.html) assure le suivi technique des développements. La version initiale a été développée par la société [MECATRAN](www.mecatran.com) pour le compte de [l'AFIMB](http://www.developpement-durable.gouv.fr/-Agence-francaise-pour-l-) et publiée en mars 2016 sous [licence GPLv3](https://github.com/afimb/gtfslib-python/blob/master/LICENSE).

# Vue d'ensemble

La solution s’appuie sur la base sqlite (dans un fichier .sqlite, ou en mémoire), mais fonctionne aussi avec postgresql ;
- la fonction première est celle de chargement de données GTFS en base, qui fait correspondre les données des fichiers GTFS vers [un modèle appelé GTFS'](https://github.com/afimb/gtfslib-python/wiki/Internal-model---GTFS') , qui normalise le format afin d’uniformiser et de simplifier les requêtes ;
- des fonctions fournissant la liste des calendriers valides pour un jour donné, la longueur d’un itinéraire, le nombre de passages à un arrêt un jour donné, l’amplitude horaire à un arrêt un jour donné, etc. seront développées.
L'architecture d'ensemble est [visible dans ce schéma](https://github.com/afimb/gtfslib-python/wiki/Architecture).

# Installation
Le guide d'installation est dans le README.
La librairie peut être installée sur tout environnement où Python fonctionne (linux, mac, windows).

# Utilisation




