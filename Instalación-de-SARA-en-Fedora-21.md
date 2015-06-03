Dependencias

Para instalar correctamente se tienen los comandos:
>```bash
# yum install -y postgresql postgresql-devel postgresql-server httpd php php-pgsql
# vi /var/lib/pgsql/data/pg_hba.conf
```
Se necesita que se cambien las palabras en el archivo pg_hba.conf cambiando peer por md5 y ident por trust de la manera:
            

>```bash
># TYPE  DATABASE        USER            ADDRESS                 METHOD
>
># "local" is for Unix domain socket connections only
>local   all             all                                     md5
># IPv4 local connections:
>host    all             all             127.0.0.1/32            trust
># IPv6 local connections:
>host    all             all             ::1/128                 trust
># Allow replication connections from localhost, by a user with the
># replication privilege.
>#local   replication     postgres                                peer
>#host    replication     postgres        127.0.0.1/32            ident
>#host    replication     postgres        ::1/128                 ident
``` 

Se programa el inicio automático con el sistema de los servicios instalados:

    # systemctl enable httpd.service
    # systemctl enable postgresql.service 

Una vez todo está corriendo, se procede a configurar la instancia de postgresql e iniciar los servicios:

    # postgresql-setup initdb
    # systemctl start postgresql.service 
    # systemctl start httpd.service

Para configurar la base de datos en postgresql se puede proceder:

    # su postgres
    $ createdb base_datos
    $ psql
    > CREATE USER nombre_usuario WITH PASSWORD 'contraseña';
    > CREATE DATABASE sara WITH OWNER = nombre_usuario ENCODING = 'UTF8' TABLESPACE = pg_default CONNECTION LIMIT = -1;

En este punto ya queda configurado todo el sistema para instalar sara.
Buena suerte.

