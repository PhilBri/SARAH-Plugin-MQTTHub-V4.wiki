## Description <a name="mqdesc"><a/>

#### Ce module a pour objet :

- D'être le **"HUB"** (concentrateur/répartiteur) de toutes les requêtes [MQTT](http://mqtt.org) entrantes ou sortantes, envoyées par les tous les plugins utilisant ce protocole.
- D'assurer et de maintenir une connexion unique au **Broker** (serveur) [MQTT](http://mqtt.org) distant, en exonérant chaque plugin de cette tâche afin d'éviter les redondances et conflits éventuels.

#### Comment ?
* En fournissant une "passerelle" entre le module [mqtt.js](https://github.com/mqttjs/MQTT.js) et l'objet `io` utilisé dans les plugins de [S.A.R.A.H.](http://encausse.net/s-a-r-a-h) et accessible:

  1. Depuis la **socket** exposée par **MQTTHub**.
  2. Depuis une des deux commandes intégrées de [SARAH]() suivantes: `SARAH.run()` ou `SARAH.call()`.

###### [_retour_](Home)
