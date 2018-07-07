## Install an Insync client 
That will connect to your Google Drive 
## Grab and install Insync package on Centos 
Create a new file `insync.repo` in `/etc/yum.repos.d/` 
as root user
`[insync]`  
`name=insync repo`  
`baseurl=http://yum.insynchq.com/centos/$releasever/`  
`gpgcheck=1`  
`gpgkey=https://d2t3ff60b2tol4.cloudfront.net/repomd.xml.key`  
`enabled=1`  
`metadata_expire=120m`  

and hit  
`sudo yum -y install insync-headless` 
as centos user 
## config insync client 
type as centos user
`insync-headless help add_account`   

go to  https://goo.gl/jv797S for getting your authorized code   
type `insync-headless start` as root   
add account  `insync-headless add_account -a <your authorized code>  -p /home/centos/library` as root

To start Insync automatically run `insync-headless set_autostart yes`. This will add an entry to the crontab of the user running Insync.  






