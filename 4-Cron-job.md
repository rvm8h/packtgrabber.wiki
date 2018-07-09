## install a cron job
if you have started insync as root type  
 `sudo crontab cronfile`     

you can cron job log file in  
`cat /var/spool/mail/centos`

all errors are in  
`cat /home/centos/log/packt.log`  

## install crontab 
type   
`crontab cronfile` 
That will install a cron job which runs a docker run and execute the script every ten minutes 
## Check 
type  
`grep CRON /var/log/cron`  
That will check all commands launch by the cron job scheduler  
and check the script log file   
`vi /home/centos/log/packt.log`

## Troubleshooting
Sometime docker run failed to extract all book from your packt library web site this is due to 



