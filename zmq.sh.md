#!/usr/bin/env bash

# zeromq
cd /opt

version="4.0.5"
wget -q http://download.zeromq.org/zeromq-${version}.tar.gz
tar -xzf zeromq-${version}.tar.gz
rm zeromq-${version}.tar.gz

cd zeromq-${version}
./configure
make
make install
ldconfig

# php-zmq
cd /opt

git clone git://github.com/mkoppanen/php-zmq.git

cd php-zmq
phpize
./configure
make
make install

echo "extension=zmq.so" | sudo tee -a /etc/php5/mods-available/zmq.ini
ln -s /etc/php5/mods-available/zmq.ini /etc/php5/fpm/conf.d/zmq.ini
php5enmod zmq

sudo service php5-fpm restart