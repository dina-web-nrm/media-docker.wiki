#See all running containers on your system
docker ps

#See all images on your system
docker images -a

#Check the GNU/Linux-distribution in your container

you start with logging in to the container.

> **docker exec -it \<container\> bash** <br>
> [root@30fe1cb9b355 wildfly]# **cat /etc/*-release** <br>
> CentOS Linux release 7.2.1511 (Core) <br>
> NAME="CentOS Linux" <br>
> VERSION="7 (Core)" <br>
> ID="centos" <br>
> ID_LIKE="rhel fedora" <br>
> VERSION_ID="7" <br>
> PRETTY_NAME="CentOS Linux 7 (Core)" <br>
> ANSI_COLOR="0;31" <br>
> CPE_NAME="cpe:/o:centos:centos:7" <br>
> HOME_URL="https://www.centos.org/" <br>
> BUG_REPORT_URL="https://bugs.centos.org/" <br>

***

# fetch a single image and run that image
1. docker pull dina/media:v0.4
2. docker run --rm -it dina/media:v0.4 bash
3. docker run -it -p 9990:9990 dina/media:v0.4

***

# remove all containers , remove all images
**Delete all containers** <br>
docker rm -f $(docker ps -a -q) <br>
**Delete all images** <br>
docker rmi -f $(docker images -q) <br>

***

# remove a single container, remove a single image
remove one image:
docker rmi dina/media:v0.4

remove a single container ( whith id = beec50b40e9cf67cddd7cf38557f60510d22d2d90182932dfd56974da5075b27 ) 
docker rm beec50b40e9cf67cddd7cf38557f60510d22d2d90182932dfd56974da5075b2