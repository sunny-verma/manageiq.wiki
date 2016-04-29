git config --global url."https://".insteadOf git://

For Ubuntu , before bundle install run this command
sudo apt-get install cmake 


to connect to postgres
vi /etc/postgresql/9.3/main/pg_hba.conf
copy over the contents from sunny

sudo apt-get install memchached

vi conf/database.yml change the username to root , password nuage1234
sudo service postgresql restart
then run ./bin/startup in the manageiq root folder