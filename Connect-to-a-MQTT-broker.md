HelloIoT requires to connect to a MQTT broker to operate. In case you do not have one you can use any available public test server. Other option is to use a provider. Or if you preffer you can install locally your own MQTT broker. All these options are described in the page [MQTT brokers](MQTT-brokers).

When starting for the first time HelloIoT it goes to the connection screen that looks like this:

![HelloIoT Connection](images/helloiot-connection.png)

In most public available MQTT brokers you only have to set the host and you can leave the rest of the fields with the default value. In the next chapters we are going to use in our examples the public broker `broker.mqttdashboard.com`. This is a broker by [HiveMQ](https://hivemq.com) that can be also used by the [HiveMQ Websockets Client Showcase](http://www.hivemq.com/demos/websocket-client/). If you do not want to setup your MQTT broker for now, you can also go with this broker or any other public broker you preffer. In the case you have your own account of a MQTT broker provider or your own installed MQTT broker you will probably need to configure the security of the connection, user, password, ...

* **Host**. Defines the host name of the MQTT broker.
* **Port**. The port of the host that is listening for MQTT connections.
* **WebSockets**. If checked, the connection with the MQTT broker will use WebSockets instead of TCP/IP Sockets.
* **SSL**. If checked the connection will be encrypted with Secure Sockets Layer. And in this case the following fields will be enabled to configure the SSL connection.
    * **Protocol**. The SSL protocol used. One of TLSv1, TLSv1.1, TLSv1.2, TLSv1.3, SSL_TLS or SSLv3.
    * **Key store**. The name of the file that contains the Key store object that you want the Key manager to use. **Password**. The password for the Key store.
    * **Trust store**. The name of the file that contains the Key store object that you want the Trust manager to use. **Password**. The password for the Trust store.
* **User name**. The user name to use for the connection. **Password**. The password to use for the connection.
* **Client ID**. The client ID is used by the server to store data related to the client. Be sure to use differents client ID in simultaneous connections to the broker.
* **Connection timeout**. Sets the connection timeout value in seconds. The maximum time interval the client will wait for the connection to be established.
* **Keep alive interval**. Defines the maximum time interval in seconds between messages sent or received. It enables the client to detect if the server is no longer available, without having to wait for the TCP/IP timeout.
* **Max inflight**. Sets the maximum number of messages in flight. You should increase this value in a high traffic environment.
* **Version**. Sets the MQTT protocol version to use.
* **Broker pane**. If Mosquitto is selected, a new panel will be added to the dashboard with units subscribed to metric system topics for the Mosquitto MQTT broker.

The next step is to design and define your dashboard adding your first units. In the next chapter you have an introduction of a few of common units provided by HelloIoT to send and receive messages.

&larr; Previous: [Install and run](Install-and-run)  
&rarr; Next: [Introduction to units](Introduction-to-units)