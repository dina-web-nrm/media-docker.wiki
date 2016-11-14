# The application server (as) cannot reach the database (db).
##  you can see the error message in wildfly's server.log

Configuration, _extract_ from  **docker-compose.yml** ( db.media and app )

> db.media:
>   image: mysql:5.6
>   env_file: .env
>   volumes_from:
>     - fs_db.media

> app:
>   image: dina/media_enhanced:v0.2
>   environment:
>    - VIRTUAL_HOST=beta-media.dina-web.net
>    - VIRTUAL_PORT=8080
>   volumes_from:
>     - fs_as
>   links:
>     - db.media:dbmedia

Start looking: log into the app-container (docker exec -it <container> bash)
$docker exec -it mediadocker_app_1 bash
you should find 'dbmedia' in the /etc/hosts-file
check the /etc/hosts-file
> [root@31e905231fac wildfly]# cat /etc/hosts | grep dbmedia
> 172.17.0.3        dbmedia ac4c0df0180b mediadocker_db.media_1

You should be able to ping dbmedia
$ping dbmedia