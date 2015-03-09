para poder tener PHP en el servidor simplemente se deben seguir las siguientes instrucciones.

Primero se instala la ultima versión de PHP en el servidor con el siguiente comando:
`sudo apt-get install php5`
![Php](../tree/master/Documentation/imagenesDocumentacion/tomkatInstall.jpg)

Luego se necesita instalar una librería que interactua con el apache server,y se instala usando el siguiente comando:
`sudo apt-get install libapache2-mod-php5`
![Php](../tree/master/Documentation/imagenesDocumentacion/LibapacheInstall.jpg)

Y finalmente se inicia el servicio de apache:
`sudo /etc/init.d/apache2 restart`
![](../tree/master/Documentation/imagenesDocumentacion/StartApache.jpg)