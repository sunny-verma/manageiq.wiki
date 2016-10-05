### Adding a new EMS through rails console
Defining new EMS   
```
def create_ems(name, protocol, hostname, port, version, userid, password)  
  attributes =      {:name                      => name + " " + hostname,  
                    :security_protocol     => protocol,  
                    :hostname              => hostname,  
                    :ipaddress             => hostname,  
                    :port                  => port,  
                    :api_version           => version,  
                    :zone                  => Zone.first}  

  ems = ManageIQ::Providers::Nuage::NetworkManager.joins(:endpoints).where(:endpoints => {  
                                                                                    :hostname =>hostname}).first  
  puts "Creating EMS for environment #{hostname}" unless ems  
  ems ||= ManageIQ::Providers::Nuage::NetworkManager.new  
  ems.update_attributes(attributes)  
  ems.save  
  
  ems.update_authentication(:default => {:userid => userid, :password => password})  
end  
```

Adding Nuage Network Manager   
```
ems = create_ems("Nuage", "ssl", "192.0.2.104", "8443", "v4_0", "csproot", "csproot")  
or 
ems = create_ems("Nuage", "ssl", "124.252.253.158", "8443", "v4_0", "csproot", "pur4-went")  

ems = ManageIQ::Providers::Nuage::NetworkManager.where(:id => $id).first
```

Adding Openstack CMS      
```
ems = ManageIQ::Providers::Openstack::NetworkManager.where(:id => $id).first  
```

Verifying CMS addition
```
ems.with_provider_connection(:service => "Network", :tenant_name => 'admin') { |con| con.subnets.first.attributes }    

ems.with_provider_connection(:service => "Network", :tenant_name => 'admin') { |con| con.subnets.get("085dd2ca-2959-401c-b865-bb5a28db4eb8").attributes }
```

### Cleaning the database
```rake evm:db:reset```

for backup:
```
pg_dump dbname > outfile
pg_dump vmdb_database  > outfile -U root -W <enter> nuage1234
```
### Restoring the database
```
psql dbname < infile
```

### Running CI tests before merging to upstream master

Run bundle exec rake db:migrate RAILS_ENV=test
Then, run the specific test with bundle exec rspec <path to file> bundle exec rspec

For Travis CI test cases , use bundle exec rspec <path-to-file>

### Enabling Fog Logs
Under Adminstrator/EVM Configuration:   
In "Advanced" tab, change :level_fog: info to debug

Then all logs will start showing up in log/fog.log