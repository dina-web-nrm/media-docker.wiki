# The application server  cannot reach the database.
The application server (as) cannot reach the database (db) <br>
you can see the error message in wildfly's server.log <br>

***

Configuration: _extract_ from  **docker-compose.yml** (only  db.media and app )

> db.media: <br>
>   image: mysql:5.6 <br>
>   env_file: .env <br>
>   volumes_from: <br>
>     \- fs_db.media <br>

> app: <br>
>   image: dina/media_enhanced:v0.2 <br>
>   environment: <br>
>    \- VIRTUAL_HOST=beta-media.dina-web.net <br>
>    \- VIRTUAL_PORT=8080 <br>
>   volumes_from: <br>
>     \- fs_as <br>
>   links: <br>
>     \- db.media:dbmedia <br>


***

Start looking: log into the app-container (docker exec -it \<container\> bash) <br>
$docker exec -it mediadocker_app_1 bash <br>
you should find 'dbmedia' in the /etc/hosts-file <br>

> [root@31e905231fac wildfly]# cat /etc/hosts | grep dbmedia <br>
> 172.17.0.3        dbmedia ac4c0df0180b mediadocker_db.media_1 <br>

You should be able to ping dbmedia <br>
> $ping dbmedia