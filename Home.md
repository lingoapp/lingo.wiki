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
* After the above install type nano static/vmux.js and change "http://localhost" to "http://yourdomain.net"
* Do the same for Bundler.js, type nano bundler.js

* apt-get install screen (Screen is often used when a network connection to the terminal is unreliable, as a dropped network connection typically terminates all programs the user was running. Running the applications under screen means that the applications don't even know the terminal has detached, and allows the user to reattach the session later and continue working from where they left off.)

* Start a screen session by typing screen -S vmux 
* npm start

* detach from screen session by pressing control A and then D
* open URL http://yourdomain.net:5000
