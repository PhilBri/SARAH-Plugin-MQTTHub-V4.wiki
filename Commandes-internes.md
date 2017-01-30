### Commandes intégrées SARAH()

Ces commandes vous permettent **uniquement de Publier** un message [MQTT](http://mqtt.org) via votre **Broker**, car elles se contentent d'appeler le module **MQTTHub** depuis votre plugin...

Toutefois, c'est généralement suffisant pour de nombreux objets connectés, qui se contentent d'envoyer des informations à intervalles réguliers sans attendre de retour particulier (cas des capteurs météo...).

Par ailleurs, ces commandes sont plus simples à intégrer à un plugin existant...

* Commandes:

        SARAH.{call}{run} ('MQTTHub', jsonMessage);

  * `jsonMessage` Tableau associatif au format `JSON` stucturé comme suit :

        jsonMessage = {topic: 'myTopic', payload: 'myMessage'}  

    * `myTopic` : **topic** sur lequel publier le message au format `String`.
    * `myMessage` : **message** à publier au format `String` ou `Buffer`.
  

> **NOTA:**  
> Consulter la documentation de [SARAH]() pour plus de précision sur ces commandes...

###### [[retour | Utilisation]]
