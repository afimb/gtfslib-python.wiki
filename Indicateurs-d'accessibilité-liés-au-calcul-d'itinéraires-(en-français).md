# Contexte
Le besoin est évident en termes d'indicateurs d'accessibilité et d'analyse de réseau : il serait très utile de pouvoir calculer le nombre d'arrêts accessibles en moins de x minutes à partir d'un arrêt GTFS, ou la durée de trajet vers une liste d'arrêts ou de points.
Néanmoins, on voit vite que pour des raisons d'architecture, il faudrait développer une seconde librairie python de calcul d'itinéraires et d'accessibilité, indépendante de gtfslib et qui pourrait être utilisée conjointement avec gtfslib.

Trois logiciels libres de recherche d'itinéraires sont a priori candidats:
- [OpenTripPlanner](https://github.com/opentripplanner/OpenTripPlanner), le plus utilisé sans doute
- [NAVITIA](http://www.navitia.io/), de Kisio Digital
- [TEMPUS](http://ifsttar.github.io/Tempus/), outil de recherche développé par l'Ifsttar et le Cerema, qui sera sûrement utilisé pour des études du Cerema pour le ministère des transports, à côté de l'outil [Musliw](http://www.infra-transports-materiaux.cerema.fr/musliw-a4652.html)

Sur le principe, une API python bien conçue vers chacun de ces logiciels permettrait son utilisation conjointe avec gtfslib.

# otp-client-lib
Pour des raisons de simplicité, un premier développement a été effectué par Mecatran, permettant d'appeler OpenTripPlanner (OTP) depuis python: https://github.com/mecatran/otp-client-lib

Une telle solution n'est pas conçue pour lancer des millions de calcul (l'API REST a un temps de réponse de 100 ms environ), mais peut être utilisée pour produire par exemple un tableau des temps de parcours entre une liste d'arrêts, ce qui est déjà intéressant. 

Pour aller plus loin il faudrait avoir accès à l'arbre des plus courts chemins sous-jacent à tout calcul d'itinéraires. 
- Pour OTP, cela pourrait se faire via l'API http://dev.opentripplanner.org/apidoc/0.15.0/resource_LIsochrone.html .
La limite de l'approche avec l'API isochrone est que l'on ne peut que savoir si un point est à l'intérieur d'une limite ou pas (à moins de x minutes d'une origine). On n'a pas de notion de temps de parcours exact, ni de nombre de
correspondances, temps de marche, etc. 
- Il existe aussi [l'API "surface"](http://dev.opentripplanner.org/apidoc/0.15.0/resource_SurfaceResource.html) mais elle est plus complexe à utiliser (stateful au niveau serveur: il faut d'abord créer des surfaces, ensuite les utiliser, et enfin les supprimer), et est limité par un nombre restreint d'opérations effectué sur le serveur (évaluation d'une population de points)
- OTP est doté aussi de [la possibilité de lancer des scripts python d'analyse de réseau](http://opentripplanner.readthedocs.org/en/latest/Scripting/), mais le scripting fonctionne en jython (une implémentation de python en java), qui est assez "exotique" techniquement, et ne s'intègre pas facilement avec d'autres librairies python : gtfslib ne fonctionne pas en jython (notamment parce que sqlAlchemy ne fonctionne pas, en tout cas pas simplement, en jython).


# Perspectives
Mecatran va étudier ce qu'il est possible de faire avec [R5](https://github.com/conveyal/r5), la nouvelle mouture d'un moteur de calcul de plus courts chemins des concepteurs d'OpenTripPlanner, dont les performances sont prometteuses, et qui pourrait bien devenir le futur moteur d'OTP.
