# Introduction
Gtfslib est une bibliothèque permettant de lire et traiter des données d'offre planifiée de transport public au format GTFS, notamment pour calculer des indicateurs.

[L'AFIMB](http://www.developpement-durable.gouv.fr/Reutilisation-des-donnees.html) est maitre d’oeuvre de la politique de l’état en matière d’ouverture des données de transport, [inscrite dans la loi](https://www.legifrance.gouv.fr/affichTexteArticle.do?idArticle=JORFARTI000030978647&cidTexte=LEGITEXT000030981713&categorieLien=id) depuis août 2015, et souhaite accompagner le mouvement d’ouverture des données de Transport Collectif qui va s’accélérer dans les mois qui viennent.

Le format de publication de données de TC le plus utilisé pour l’open data est [le format GTFS](http://www.normes-donnees-tc.org/format-dechange/donnees-theoriques/gtfs-correspondance-avec-neptune-et-autres-normes/).
Le langage le plus répandu parmi les acteurs réalisant des études de transport et d’analyse territoriale (qui sont les utilisateurs visés en priorité) est sans doute [le langage Python](https://www.python.org/).

L’AFIMB souhaite favoriser l’émergence d’une communauté d’acteurs contribuant à l’amélioration d’outils librement réutilisables facilitant l’accès à la donnée de transport collectif et a lancé une consultation visant à une librairie python permettant de visualiser et calculer des indicateurs à partir de données de transport collectif au format GTFS, diffusée sous licence open source et conçue pour être facilement extensible.

[Le CEREMA](http://www.territoires-ville.cerema.fr/information-multimodale-r213.html) assure le suivi technique des développements. La version initiale a été développée par la société [MECATRAN](www.mecatran.com) pour le compte de [l'AFIMB](http://www.developpement-durable.gouv.fr/-Agence-francaise-pour-l-) et publiée en mars 2016 sous [licence GPLv3](https://github.com/afimb/gtfslib-python/blob/master/LICENSE).

# Vue d'ensemble

La solution s’appuie sur la base [sqlite](https://www.sqlite.org/) (dans un fichier .sqlite, ou en mémoire), mais fonctionne aussi avec postgresql. L'architecture d'ensemble est [visible dans ce schéma](https://github.com/afimb/gtfslib-python/wiki/Architecture). ![Architecture de gtfslib](https://raw.githubusercontent.com/afimb/gtfslib-python/master/doc/architecture.png)

1. la fonction première est celle de chargement de données GTFS en base: elle fait correspondre les données des fichiers GTFS avec [un modèle appelé GTFS'](https://github.com/afimb/gtfslib-python/wiki/Internal-model---GTFS') , qui normalise le format afin d’uniformiser et de simplifier les requêtes ;
2. des fonctions d'accès aux données (DAO) via des objets métier alignés sur le modèle GTFS' ; l'accès aux données peut se faire en filtrant en fonction de l'arrêt, de la date, etc. ; si besoin, il reste possible de faire des requêtes complexes directement en SQL via la DAO ;
3. des programmes python de calcul d'indicateurs utilisant les fonctions d'accès aux données pour fournir tout type de traitement, par exemple la liste des calendriers valides pour un jour donné, la longueur d’un itinéraire, le nombre de passages à un arrêt un jour donné, l’amplitude horaire à un arrêt un jour donné, etc. ; de nouveaux programmes peuvent être développés en utilisant le mécanisme de plug-in, sur la base des plugs-ins existants, soit à ce jour:
  1. Test du caractère urbain ou non-urbain d'une ligne de transport, sur la base des règles définies dans le [décret n° 2015-1610 du 8 décembre 2015](http://www.legifrance.gouv.fr/affichTexte.do?cidTexte=JORFTEXT000031589954), qui implique le calcul de l'espacement moyen des arrêts et de la variation de fréquence de passage entre heures creuses et heures de pointe
  2. Calcul de la fréquence de passages à un arrêt ou à un [regroupement d'arrêts](https://github.com/afimb/gtfslib-python/wiki/Stop-clustering)
  3. Calcul du nombre de courses par jour, pour une ligne

La librairie peut bien sûr être utilisée comme [API python - détaillée dans le wiki -](https://github.com/afimb/gtfslib-python/wiki/API-usage-tutorial) ou comme programme (pour les plug-ins).


# Installation
Les instructions d'installation sont [dans le README](https://github.com/afimb/gtfslib-python/blob/master/README.md).
La librairie peut être installée sur tout environnement où Python fonctionne (linux, mac, windows).
Sous windows ou linux, il existe des programmes permettant d'utiliser git avec une interface graphique, comme https://git-scm.com/download/win .
* Pour cloner le code, si on n'a pas d'accès SSH, on peut faire ` git clone https://github.com/afimb/gtfslib-python.git ` au lieu de  ` git clone git@github.com:afimb/gtfslib-python.git `

* Ensuite pour mettre à jour, `git pull . `
puis `pip install . --upgrade`

* en cas de problème de droits sous linux, essayez d'ajouter `sudo -H` avant la commande.

* Comme recommandé sur l'aide gtfslib, ça peut valoir la peine (notamment si plusieurs versions de python sont installées sur votre machine) d'utiliser python avec `virtualenv`.
Cf. http://sametmax.com/les-environnement-virtuels-python-virtualenv-et-virtualenvwrapper/ pour des explications.

* Pour installer la librairie python, il faut commencer par installer pip. Le plus simple est [de télécharger get-pip.py](https://pip.pypa.io/en/stable/installing/#installing-with-get-pip-py) 

* Si votre machine est derrière un proxy, il faut adapter les commandes:
`python get-pip.py --proxy="[user:passwd@]proxy.server:port"`
De même pour git, le cas échéant.

# Utilisation
L'utilisation est décrite [dans le README](https://github.com/afimb/gtfslib-python/blob/master/README.md) et [plus en détail dans le wiki](https://github.com/afimb/gtfslib-python/wiki/API-usage-tutorial) .

Une fois installée, la librairie peut être utilisée soit via l'API python, soit en ligne de commande (chargement de données, "plug-ins" de calculs d'indicateurs.

### chargement de données
La première chose à faire est de récupérer des données GTFS,
par exemple dans [la liste maintenue par l'annuaire PASSIM du CEREMA](http://petitpois.passim.info/poi/search?q=gtfs), puis de les charger en base.
```
$ gtfsdbloader -h
$ gtfsdbloader test.sqlite --load=data/tatro.zip --id='tatro'
```

### plug-in
On peut ensuite utiliser un plug-in pour calculer des indicateurs relatifs à ces données. La commande `gtfsrun -l` affiche la liste des plug-ins disponibles.
- Le plug-in DemoPlugin est juste un exemple qui montre le principe:
`gtfsrun test.sqlite DemoPlugin --printtrips`

- Pour tester si les données correspondent à de l'urbain ou de l'interurbain selon le décret de décembre 2015
`gtfsrun test.sqlite Decret_2015_1610`

- Pour afficher le nombre de courses dans une journée, par itinéraire, pour un jour donné:
`gtfsrun db.sqlite TripsPerDay --filter="(CalendarDate.date>='2013-12-19')" --byroute`

- L'idée du plug-in GtfsExport est de pouvoir exporter les données GTFS au format GTFS' normalisé. _Il ne fonctionne pour l'instant que pour exporter le fichier stop_times.txt avec des valeurs interpolées_ lorsqu'elles étaient manquantes dans le fichier initial (ce qui est autorisé par GTFS). Les temps sont toujours interpolés selon le shape_dist_traveled.
L'option "--skip_shape_dist" ne fait que le supprimer à l'export (pour éviter d'avoir des conflits avec les shapes du GTFS initial si il y en avait). La méthode de calcul du shape_dist_traveled des stops_times GTFS' dépend des cas de figure (mais dans tous les cas l'interpolation des temps se base sur une simple interpolation linéaire de la distance):
  1. pas de shapes dans le fichier importé: distance à vol d'oiseau entre arrêts
  2. avec shapes:
    Sans shape_dist_traveled: on calcule le shape_dist_traveled en déterminant la position projetée sur la shape selon la position des arrêts (avec possibilité d'erreur si forme très compliquée avec des boucles...)
    Avec shape_dist_traveled: on renormalise simplement la valeur existante en mètres.
`gtfsrun stan.sqlite GtfsExport`

### API
On peut aussi bien sûr utiliser l'API python:
```
from gtfslib.dao import Dao
dao = Dao("test.sqlite")
for stop in dao.stops():
    print(stop.stop_name)
for route in dao.routes(fltr=Route.route_type == Route.TYPE_BUS):
    print("%s: %d trips" % (route.long_name, len(route.trips)))
```
Pour plus d'exemples et d'explications, [consultez le wiki (en anglais)](https://github.com/afimb/gtfslib-python/wiki/API-usage-tutorial).

### regroupement des arrêts
Les données GTFS ne sont pas forcément regroupées dans des zones d'arrêt (_stations_), ou quand elles le sont, le regroupement est parfois incomplet ou pas pertinent selon les analyses que l'on souhaite effectuer.
Gtfslib propose un [mécanisme de regroupement (clustering), décrit en détail dans le wiki en anglais](https://github.com/afimb/gtfslib-python/wiki/Stop-clustering).

# Contribuer
Cette librairie est open source, les contributions sont les bienvenues, que ce soit pour faire remonter [des problèmes ou des propositions](https://github.com/afimb/gtfslib-python/issues), ou [des corrections](https://github.com/afimb/gtfslib-python/pulls), merci.
N'hésitez pas à nous contacter pour toute question [d'utilisation basique](https://github.com/PatGendre/) ou [plus technique](https://github.com/laurentg/).

