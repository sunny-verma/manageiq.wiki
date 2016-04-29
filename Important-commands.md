git config --global url."https://".insteadOf git://

For Ubuntu , before bundle install run this command:

sudo apt-get install cmake 


to connect to postgres
vi /etc/postgresql/9.3/main/pg_hba.conf
copy over the contents from sunny

sudo apt-get install memcached

vi conf/database.yml change the username to root , password nuage1234
sudo service postgresql restart
then run ./bin/startup in the manageiq root folder

create database vmdb_development;
create user root;
\password vmdb_development
nuage1234
nuage1234
ALTER USER root WITH SUPERUSER;
grant all privileges on database vmdb_development to root;

change your vi /etc/postgresql/9.3/main/pg_hba.conf to 
# Database administrative login by Unix domain socket
local   all             postgres                                md5

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 md5

then sudo service postgresql restart