# Login and check the GNU/Linux-distribution of your system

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

# remove containers , remove images
**Delete all containers** <br>
docker rm -f $(docker ps -a -q) <br>
**Delete all images** <br>
docker rmi -f $(docker images -q) <br>