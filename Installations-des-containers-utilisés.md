<ul>
<li>Installation du container de base de données</li>

***
docker pull thofey/mysql:5.6

***
docker container run \
 --detach \
 --name mysql \
 -e MYSQL_ROOT_PASSWORD=your_password \
 mysql:5.6

***
<li>Installation du container de virtualhosting</li>

***
docker pull thofey/apache

***
docker container run \
--detach \
--publish 80:80 \
--name apache \
mysite
***
<li>Installation du container DNS</li>

***
docker pull thofey/bind

***

docker container run \
--detach \
--name bind \
bind

***

<li>Installation du container de service mail </li>
<p>Basé sur l'image de l'utilisateur tvial de github</p>

***

curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh<br>

curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist<br>

curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

***

./setup.sh email add <user@domain> [<password>]<br>
./setup.sh config dkim

***

docker-compose up -d mail

***

<li>Installation du container de VOIP</li>

***

docker pull thofey/voip

***

docker-compose up -d

***
</ul>