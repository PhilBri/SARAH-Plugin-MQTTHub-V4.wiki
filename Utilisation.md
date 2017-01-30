## Utilisation <a name="mqutil"></a>

Lors de la création de vos plugins ou de la modification de plugins existants, vous pouvez utiliser les solutions suivantes qui vous éviterons de
programmer l'accés à un **broker**.

D'autre part - ce qui était mon cas -, si plusieurs de vos modules utilisent [MQTT](http://mqtt.org), il n'y aura pas de conflits ni de redondance... 

Vous pouvez utiliser soit:

* Les [commandes internes](Commandes internes) de **SARAH**

* Les [Sockets](Sockets) (Nativement sur la V4 de **SARAH** et via la librairie [socket.io](http://socket.io) pour la V3).

###### [_retour_](Home)