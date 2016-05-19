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