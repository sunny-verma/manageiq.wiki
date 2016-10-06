#### Setting up rails

```git config --global url."https://".insteadOf git://```

For Ubuntu , before bundle install run this command:   
```
https://gorails.com/setup/ubuntu/14.10
```
or
```
https://gorails.com/setup/ubuntu/16.04
```

Then source   
```
source ~/.rvm/scripts/rvm
sudo apt-get install cmake
sudo apt-get install memcached
```


#### Setting up PostGRE SQL
sudo -u postgres psql   
```
create database vmdb_development;   
create user root;
\password root
nuage1234
nuage1234
ALTER USER root WITH SUPERUSER;
grant all privileges on database vmdb_development to root;
ALTER DATABASE vmdb_development OWNER TO root;
```
change your vi /etc/postgresql/9.3/main/pg_hba.conf to 
```
 # Database administrative login by Unix domain socket
local   all             postgres                                md5

 # TYPE  DATABASE        USER            ADDRESS                 METHOD

 # "local" is for Unix domain socket connections only
local   all             all                                     trust
 # IPv4 local connections:
host    all             all             127.0.0.1/32            trust
 # IPv6 local connections:
host    all             all             ::1/128                 md5
```
then sudo service postgresql restart
 you should be able to conenct to database using :
```psql -U postgres -d vmdb_development -W (enter your password)```


#### Setting up ManageIQ and starting rails console

./bin/setup   
bundle exec rails c

#### Error handling for rails server

In case you run into the es6-shim not installed error from invoking the UI with 
```
bundle exec rails s -p 3003
```
run the following command on the terminal    
```
 sudo npm install -g bower  
```
npm config set strict-ssl false  
npm config set registry "http://registry.npmjs.org/"   
npm --proxy http://global.proxy.alcatel-lucent.com:8000 install es6-shim    


#### Executing EVM
bundle exec rake evm:start   
bundle exec rake evm:status     
bundle exec rake evm:kill    

#### Accessing OpenStack from ManageIQ console
There is a caveat if you are trying to reach Openstack from the console of ManageIQ, you need to install the following     
sudo apt-get install python-neutronclient    
sudo apt-get install python-keystoneclient     

####Nuage VSD Managed Subnet creation ############
```
neutron subnet-create <name of network> <CIDR block/netmask> --name <subnet name> --nuagenet <Subnet UUID from VSD> --net-partition <Enterprise or organization name on VSD>

for ex: neutron subnet-create --name vsd_m_subnet2 <net-id> 10.70.46.0/24 --net-partition=Nuage_Partition --nuagenet=<vsd-subnet-id>
```

change .bowerrc for proxy issues:
```
$ cat .bowerrc 
{
  "directory": "vendor/assets/bower_components",
  "registry": "https://bower.io",
  "registry": "http://bower.herokuapp.com",
  "strict-ssl": false
}
```

#### Enabling ports on OpenStack to enable FOG access
Ports to enable:
5000, 6080, 8004, 8080, 8122, 8773, 8774, 8776, 8777, 8888, 9292, 35357

Command to enable ports:
```
sudo iptables -t nat -A PREROUTING -p tcp --destination-port 5000 -j DNAT --to-destination 10.0.0.10:5000
```

Command to access jumpbox from ManageIQ VM:
```
iptables -t nat -A OUTPUT -d 10.0.0.10 -j DNAT --to-destination 124.252.253.158
```

#### Start rails server and display UI on different machine

If you want a specific IP   
```bundle exec rails s -p 3003 -b 192.168.122.101```

Tunnel to the specific IP from jumpbox/host-machine   
```ssh -L 9020:192.168.122.101:3003 root@135.227.146.166```