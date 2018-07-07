## Install Grabber in a Docker container
### Create a pack Publishing account 
Got to https://www.packtpub.com/register and create an account 

### Get your first book 
Login to your new packt account and hit a new tab in your browser , go to  https://www.packtpub.com/packt/offers/free-learning 

get a free book and check whether your ebook is in library 
by going to MyAccount on the right-top of your screen and select myEbook.
  
### Create .netrc file
Create a directive named `private` under `grabber` directory 
Create a `.netrc` file  which contains the following lines: 

`machine localhost`

`login  yourusername `

`password yourpassword`

Keep all *.cfg files as they are since Pack Publishing has set up a ReCAPTCHA in its free book web page many parameters failed to work now.

## Build packgrabber docker image
In the `grabber` directory type 

` docker build -t packtgrabber . `

## First Test 
on your localhost type as a user centos hit 
 
 `docker run -it -v /home/centos/library:/opt/library --name mybook packtgrabber`

you should see your book in `/home/centos/library directory` 


