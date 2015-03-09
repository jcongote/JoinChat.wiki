Tomcat

Tomcat es un contenedor Web con soporte de servlets y JSPs. Puede ser utilizado como servidor web por si mismo. Para instalar Tomcat utilizamos los siguientes comandos:

_kpm install tomcat_

Luego se crea un usuario y contraseña, para lo cual se añade esta línea debajo de `</tomcat-users>`  en el archivo tomcat-users.xml que se encuentra en la carpeta config:
`<user name="anyusername" password="anypassword" roles="admin-gui,manager-gui>`

y ahora ya podemos iniciar el tomcat en el servidor con el siguiente comando:
_bash tomcat/bin/startup.sh_