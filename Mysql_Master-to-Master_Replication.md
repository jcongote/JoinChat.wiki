Una vez instalado mysql en cada equipo, vamos al archivo my.cnf(`$ sudo vi /etc/mysql/my.cnf`) y editamos lo siguiente:

`# bind-address = 127.0.0.1`
`server-id = 1` #(este id debe ser diferente en cada equipo)
`log_bin = /var/log/mysql/mysql-bin.log`
`expire_logs_days = 10`
`max_binlog_size = 100M`
`binlog_do_db = masterdbname`
`binlog_ignore_db = mysql` #(no es necesario)

Luego se reinicia el servicio de mysql:

`$ sudo /etc/init.d/mysql restart`

Luego en cada equipo master(si es master-to-master en ambos equipos) se crea un usuario en mysql con permisos de replicación, de la siguiente manera: 

`mysql> GRANT REPLICATION SLAVE ON *.* TO 'user'@'%' IDENTIFIED BY 'password';`
`mysql> FLUSH PRIVILEGES;`

Luego en el equipo esclavo(si es master-to-master en ambos equipos) se le dice cual va a ser el maestro, así:

`mysql> CHANGE MASTER TO MASTER_HOST='10.10.0.1', MASTER_USER='user', MASTER_PASSWORD='password'`
`, MASTER_LOG_FILE='mysql-bin.000034', MASTER_LOG_POS=443;`

el MASTER_LOG_FILE y MASTER_LOG_POS se sacan escribiendo lo siguiente en el equipo master:

`mysql> show master status;`

luego se inicia el esclavo con el siguiente comando:

`mysql> START SLAVE;`

finalmente para verificar que todo salga bien se escribe lo siguiente:

`mysql> show slave status \G`

y debe salir algo como waiting for master to send event.

Vale la pena aclarar que las bases de datos de los dos equipos se deben encontrar en el mismo estado(mismas tablas y datos insertados) en el momento de la configuración.