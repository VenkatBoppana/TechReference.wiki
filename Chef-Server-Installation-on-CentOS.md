Welcome to the VenkatWiki wiki!

# Chef Server installation

1. Build CentOS server in Azure with F2s (2 cores, 4 GB ram)
2. Using Putty, Login to ChefServer with private key
3. Download the On-premise standlone rpm package from https://downloads.chef.io/chef-server/.

 ### wget  https://packages.chef.io/files/stable/chef-server/12.12.0/el/7/chef-server-core-12.12.0-1.el7.x86_64.rpm

4. Install the Chef server rpm
 ### rpm -Uvh /tmp/chef-server-core-<version>.rpm

5. Run the following to start all of the services:

 ### chef-server-ctl reconfigure

6. Run the following command to create an administrator:

 ### chef-server-ctl user-create < chef_user > < First_Name > < Last_Name > < email_ID > <'password'> --filename chefppk

7. Download the ppk file (chefppk) to your local pc or copy the content using vim editor

8. Install the Management Console is to log in as root and type these commands:

 ### chef-server-ctl install chef-manage 

 ### chef-server-ctl reconfigure 

 ### chef-manage-ctl reconfigure 
 
9. Add ports 80, 443 ports to incoming traffic for VM's network security group in Azure

10. Logon to  Chef Server URL using the created user from step 6 -- > https://< IPAddress or hostname >/login

11. Create Organization 