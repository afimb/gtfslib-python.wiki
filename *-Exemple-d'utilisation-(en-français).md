## L'exemple de l'open data de Grenoble
Pour illustrer le fonctionnement de gtfslib,
nous prendrons à titre d'exemple le jeu de données du [réseau transport collectif de Grenoble](http://www.tag.fr/), [publié par la Métropole](http://www.metromobilite.fr/pages/opendata/OpenDataHorairesTheoriques.html#).
Les exemples sont faits avec des données téléchargées le 22/01/16.

On importe les données dans une base de données tag.sqlite que l'on crée pour l'occasion:
```
$gtfsdbloader tag.sqlite --load=data/tag.zip --id='tag'
Importing feed ID 'tag'
Imported 0 feedinfo
Importing agencies...
Imported 1 agencies
Importing zones, stations and stops...
Imported 0 zones, 2222 stations and 2222 stops
...
Importing trips...
Imported 23215 trips
...
Normalizing trips...
...
Expanding frequencies...
Expanded 0 frequencies to 0 trips.
Feed 'tag': import done.
```

Pour visualiser les données en base, vous pouvez utiliser la ligne de commande sqlite ou un logiciel comme [SqLite DataBase Browser](http://sqlitebrowser.org/), qui fonctionne sur tous les systèmes.

Les fonctions d'accès aux données permettent de manipuler les données "métier" du TC : itinéraires (routes), courses (trips), arrêts (stops), calendriers, etc.
Pour reprendre [les exemples du tutoriel wiki](https://github.com/afimb/gtfslib-python/wiki/API-usage-tutorial) - à noter qu'on n'utiliser pas ici virtualenv mais qu'il faudrait, selon l'installation effectuée - :
```
$python
>>>from gtfslib.dao import Dao
>>>dao = Dao("tag.sqlite")
>>>route = dao.route('A',feed_id="tag")
>>>print(route)
<Route(id=tag/A, {u'route_type': 0, u'route_long_name': u'Fontaine La Poya / Echirolles Denis Papin', u'route_color': u'0076BE', u'route_text_color': u'FFFFFF', u'agency_id': u'SEM', u'route_id': u'A', u'feed_id': u'tag', u'route_short_name': u'A'})>
>>>from gtfslib.model import Stop,StopTime,CalendarDate,Route,Trip,Calendar
>>>gares = dao.stops(fltr=Stop.stop_name.ilike("%gare%"),feed_id="tag")