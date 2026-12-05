# syntax=docker/dockerfile:1
#
# Image PostgreSQL de PPS : image officielle Alpine (la moins exposée aux
# failles connues parmi les variantes officielles), épinglée par empreinte.
#
# On retire gosu, utilisé seulement pour abandonner les droits root au
# démarrage : c'est le seul composant de l'image signalé avec des failles
# hautes ou critiques (bibliothèque standard Go ancienne). Le conteneur
# tourne directement sous l'utilisateur postgres, sans jamais être root.

FROM postgres:19.0-alpine3.24@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f
RUN rm -f /usr/local/bin/gosu
USER postgres
