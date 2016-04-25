This document must be structured in future. That's only my iPhone notes, but better than nothing!...

Oracle JAVA 8 Install:

echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee /etc/apt/sources.list.d/webupd8team-java.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
apt-get update
apt-get install oracle-java8-installer
apt-get install oracle-java8-set-default

java -version

https://github.com/vroyer/elassandra/releases/download/v2.1.1-6/elassandra-2.1.1-6.tar.gz 
sudo apt-get install python-pip
sudo apt-get install build-essential python-dev
sudo apt-get install libev4 libev-dev

elasticsearch as root in elasticsearch.yaml
JVM_OPTS="$JVM_OPTS -Des.insecure.allow.root=true" 
In cassandra link

Apt-get install curl



Set variables in .bashrc
export CASSANDRA_HOME='/etc/elassandra/elassandra-2.1.1-6'
export CASSANDRA_CONF="$CASSANDRA_HOME/conf"

chmod 755 /etc/init.d/elassandra
