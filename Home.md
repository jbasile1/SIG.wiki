***
# Fiche Geotools JAVA
***
## Objectif : développer un simulateur de suivi de flotte en mode client / serveur
### Fonctionnement de l’outil :

* Un serveur est à l’écoute de clients (livreurs).    
* Lorsqu’un client se connecte il transmet sa position et le serveur leur transmet une destination dans le réseau routier (_**tirage aléatoire sur l’ensemble des nœuds**_).    
* Le client recherche alors la meilleure route pour s’y rendre.    
* Puis il parcourt les sommets jusqu’à destination (_il envoie sa position à chaque sommet pour simuler_
_un GPS_).    
* Lorsqu’il est arrivé, le serveur lui renvoie une nouvelle destination.    
* Le serveur visualise en temps réel la position des clients.

### Environnement : 
* Eclipse
* JAVA
* L'api geotools

**_L’API geotools_** permet d’accéder à des couches d’information spatiales, de les afficher et de les manipuler.    

### Quelques pistes pour les différentes étapes :
* Chargement des données : 
    * File
    * SimpleFeatureCollection
    * FileDataStoreFinder
* Création du graph : 
    * FeatureGraphGenerator,
* Recherche du plus court chemin : 
    * DijkstraShortestPathFinder
* Affichage : 
    * JMapFrame
    * addLayer

### Quelques liens :
* [Tutoriel GeoTools](http://docs.geotools.org/latest/userguide/tutorial/)
* [Tutoriel Graph GeoTools](http://docs.geotools.org/stable/userguide.old/extension/graph/index.html)

### Remarques :

Les lignes de la couche représentant le réseau routier doivent être connectées au niveau des extrémités uniquement (start, end).    
Deux lignes partageant un sommet interne à la polyligne ne seront donc pas considérées comme connectées.   
 
A partir d’une couche de lignes le graph sera construit par l’API de la manière suivante :    

    V = [] : ensemble des sommets
    E = [] : ensemble des arrêtes
    R représente un enregistrement de la couche    
    R.VA est le point de départ de la polyligne
    R.VB est le point d’arrivée de la polyligne.
    
    Pour chaque enregistrement R de la couche    
        Si R.VA n’est pas dans V
            On ajoute VA à V
        Si R.VB n’est pas dans V
            On ajoute VB à V
            On ajoute [VA, VB] à E
    Fin    

Lors du calcul du chemin de longueur minimal entre deux nœuds du graph, les nœuds sont affichés dans l’ordre inverse (de la destination à la source).    

    Path.getNodes() : [VDest, ..., VSource]    

Les arrêtes sont données dans le même ordre avec indication du sens

    Path.getEdges() : [VDest, Vn], [Vk, Vi], ...    

> Attention pour le parcourt du chemin par le client, il se peut que les sommets de la polyligne entre deux nœuds ne soient pas dans l’ordre du parcours à réaliser (cela dépend de l’ordre dans lequel ont été stockées les lignes dans la couche).    

> Exemple :    
> si `path.getNodes()` renvoie : `[VDest, ……, Vk,Vk-1, ….., VSource]`

> Il se peut que `Path.getEdges()` renvoie : `[Vk-1,Vk]`, dans ce cas il faudra parcourir la polyligne correspondante de Vk vers Vk-1    