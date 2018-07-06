## Pre-requisite
Go to Lunanode web site, create an account and select a VM SSD-Cached-Standard of 4096 Mb of RAM and 70Gb of storage. Select centos 7 as the operating system of your new VM. 

If previously you've registered an ssh key select it otherwise Lunanode provides a password for the main user named centos

From your localhost, type ` ssh centos@<your_lunanode_vm__public_ip_address>` for getting in. 

## Customize your .bashrc file 
 
`vi .bashrc`

Add at the end of file 

`alias ll='ls -alrt'` # list all files, even the hidden one, in reverse order last created file at the end of the list 

`alias cls='clear'`   clear screen a la Windows



