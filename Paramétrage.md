## Paramétrage

Pour utiliser **MQTTHub** vous devez pouvoir vous connecter à un serveur ou à un service de serveur [MQTT](http://mqtt.org) communément appellé **Broker**.

* Soit en local : 
    * Connexion à un NAS, un ordinateur, etc... Sur lequel un serveur [MQTT](http://mqtt.org) est actif.
  

* Soit en ligne :
    * Plusieurs prestataires vous offrant leurs services ([CloudMQTT](https://www.cloudmqtt.com), [HiveMQ](http://www.hivemq.com/try-out)...).

Vous devrez alors, renseigner les champs correpondants dans les "paramêtres" de **MQTTHub** avec les éléments que vous aurez récupérés lors du paramêtrage
ou de l'enregistrement de votre **Broker**.

Soit les rubriques suivantes dans la configuration de **MQTTHub**:
  

* `Host` : Adresse ip du **Broker** (sans préfixe `http://`).
* `User` : Login du compte utilisateur.
* `Password` : Mot de passe rataché à l'utilisateur ci-dessus.
* `Port` : Numéro du port de connexion utilisé par le **Broker**.
  
  
> **NOTA:**  
> Pour l'instant, **mqtthub** ne gère pas les connexions sécurisées via **https** ou **OAuth**

###### [_retour_](Home)
