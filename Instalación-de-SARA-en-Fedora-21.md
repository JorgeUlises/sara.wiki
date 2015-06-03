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

<!-- Se programa el inicio autom -->

    systemctl start httpd.service
    
    systemctl enable postgresql.service 
