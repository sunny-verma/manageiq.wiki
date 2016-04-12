# Nuage : Network Provider

## Questions:

1. Hierarchy/Architecture
   - If different service (network) providers are available and a EMS uses one of them
     - Is Nuage a stand alone network provider? or is it just one of the network providers of a EMS?
   - For each service provider:
     - How to figure out which provider is selected/present from ManageIQ
       - Keystone database - identifying the network provider
     - Way to provide provider specific information

2. Creating PRs for DB Schema changes (BZs)
   - Extra elements in Cloudforms db exclusive to Nuage
   - Network Group, NetworkSubnet, Network Port analogous calls in Nuage?

3. Coordinate to write views for Nuage PR
   - For new tables or new fields withing existing tables

4. Current view for compute
   - Shows VM level information - IP address/port etc. 
     - Will the networking information be shown here
     - If yes, then how - dependent on Network Provider or will go to Network view?

5. How to build and deploy standalone ManageIQ code
    - How to trigger the code? (How to invoke the Nuage provider)
    - How to test an end to end code by providing inputs and check the ManageIQ database

04/12/2016

- Does ManageIQ save different database tables for different EMS ?


