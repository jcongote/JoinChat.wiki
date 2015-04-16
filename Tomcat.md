Tomcat

Tomcat es un contenedor Web con soporte de servlets y JSPs. Puede ser utilizado como servidor web por si mismo. Para instalar Tomcat utilizamos los siguientes comandos:

`kpm install tomcat`

Luego se crea un usuario y contraseña, para lo cual se añade esta línea antes de `</tomcat-users>`  en el archivo tomcat-users.xml que se encuentra en la carpeta config y el roleuser:

`<role rolename="admin-gui"/>   `
                                                                                       
`<role rolename="manager-gui"/>`

`<user name="juancho" password="12345" roles="admin-gui,manager-gui"/> `

y ahora ya podemos iniciar el tomcat en el servidor con el siguiente comando:
`service tomcat7 start`