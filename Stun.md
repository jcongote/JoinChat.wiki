Para instalar Stun se ejecuta el siguiente comando:
1. `$sudo npm install -g stunsrv`

y para correrlo se ejecuta `$ stunsrv`:

`$ stunsrv firstIP secondIP firstPort secondPort externalIP0 externalIP1`

y esto es lo que debe ir en el cliente Stun:

`var stun = require('stunsrv');`

`//var STUN_SERVER_ADDR = "dntg-stun.usrd.scea.com";`

`//var STUN_SERVER_ADDR = "stun1.noc.ams-ix.net";`

`var STUN_SERVER_ADDR = "172.16.4.6";`

`var client = stun.createClient();`

`client.setServerAddr(STUN_SERVER_ADDR);`

`client.start(function(result)`

`{`
    `var mapped = client.getMappedAddr();`

    // Dump client properties
   `console.log("Complete(" + result + "): " + (client.isNatted()?"Natted":"Open") + " NB=" + client.getNB() + " EF=" + client.getEF() + " (" + client.getNatType() + ") mapped=" + mapped.address + ":" + mapped.port + " rtt=" + client.getRtt());`

    client.close(function()
    {
        console.log("All sockets closed.");
    });
`});`


Otra implementacion:

$ sudo apt-get install g++
$ sudo apt-get install make
$ sudo apt-get install libboost-dev # For Boost
$ sudo apt-get install libssl-dev # For OpenSSL

Luego entro al directorio stunserver
$ cd stunserver
$ make
$ ./stunserver , Por defecto el puerto en el que corre este servicio es el 3478
