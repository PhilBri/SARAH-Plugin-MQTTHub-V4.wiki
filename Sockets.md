## Commandes via `socket()`

**MQTTHub** expose une **socket** directement utilisable dans le code de votre plugin et, contrairement aux commandes intégrées de [SARAH](), vous pourrez **Publier et recevoir** des messages [MQTT](http://mqtt.org)...

---
> **Important**  
> * [SARAH]() V3 nécessite que [socket.io](http://socket.io) soit téléchargé et disponible dans le répertoire `node_modules` de votre plugin.
>
> * [SARAH]() V4 inclus cette librairie qui est disponible dans le code via la fonction: `exports.socket = function (io, socket { }`.

---

Utilisez les appels à [socket.io](http://socket.io/) suivants dans le code de votre plugin (**NodeJS** ou **JQuery** si portlet) en respectant la chronologie ci-aprés:

* 1 - Connexion de votre plugin à **MQTTHub**:

        socket.emit ('MQTTHub', 'pluginName');

  * `pluginName` : Nom de votre plugin .
  

* 2 - Abonnement à un **topic**: 

        socket.emit ('subscribe', 'myTopic');  

  * `myTopic` : Nom du topic choisi au format `String`.
  

* 3 - Publication d'un **message** sur le **topic**:

        socket.emit ('publish', {topic: 'myTopic', payload: 'myMessage'});

  * `myTopic` : Nom du **topic** vers lequel le message est destiné au format `String`.  
  * `myMessage` : Message à publier sur `myTopic` au format `String` ou `Buffer`.
  

* 4 - Réception d'un **message**:

        socket.on ('mqtt-message', function (retMessage) {
            info ('Message reçu = %s \n depuis le topic : %s', retMessage.payload, retMessage.topic);
        })

  * `retMessage`: Message reçu au format `JSON`.

        retMessage = {topic: 'topic', payload: 'message'}
  

* 5 - Désabonnement du **topic**:

        socket.emit ('unsubscribe', 'myTopic');

  * `myTopic` : Nom du topic choisi au format `String`.
  

> **NOTA**  
> Le topic sera aussi à paramétrer dans la configuration de votre **Broker**...

###### [_retour_](Utilisation)
