# Commandes docker

## IMAGES
**Lister toutes les images**

`docker images`

**Supprimer toutes les images**

`docker rmi $(docker images -q) -f`

**Supprimer toutes les images sans tag**

`docker rmi $(docker images | grep "^<none>" | awk '{print }')`

**Création d'une image**

`docker build -t <nom-image> <chemin-Dockerfile>`


## CONTAINERS
**Lister tous les containers**

`docker ps -a`

**Lister tous les containers actifs**

`docker ps`

**Stopper tous les containers**

`docker stop $(docker ps -a -q)`

**Supprimer tous les container**

`docker rm $(docker ps -a -q)`



## VOLUMES

**Lister tous les volumes**

`docker volume ls`

**Supprimer tous les volumes**

`docker volume rm $(docker volume ls -q)`
