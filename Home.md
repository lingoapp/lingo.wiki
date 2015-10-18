# Installing Vmux on Debian Wheezy, January 2015

I installed Debian 7.8.0 in Virtualbox first, to test and then repeated the steps on my own live server.

***

* apt-get install build-essential sudo openssh-server vim git
* apt-get install curl
* curl -sL https://deb.nodesource.com/setup | bash -
* apt-get install -y nodejs
* npm i -g gulp
* apt-get install redis-server
* mkdir /srv/www
* cd /srv/www
* git clone https://github.com/malditogeek/vmux
* cd vmux
* npm i -g nodemon
* npm i coffee-script
* npm i express
* npm i everyauth
* npm i redis
* npm i helmet
* npm i ntwitter (returned: "npm WARN deprecated ntwitter@0.5.0: Unmaintained")
* npm i connect-redis
* npm i jade
* in ./static/vmux.js and Bundler.js change "http://localhost" to "http://yourdomain.net"

* open a screen session in which to run vmux (screen -S vmux)
* npm start

* detach from screen session
* open URL http://yourdomain.net:5000
