## Install Grabber in a Docker container
### Create a pack Publishing account 
Got to https://www.packtpub.com/register and create an account 
### Create .netrc file
Create a directive named `private` under `grabber` directory 
Create a `.netrc` file  which contains the following lines: 

`machine localhost`

`login  yourusername `

`password yourpassword`

Keep all *.cfg as they are since Pack publishing has set up a ReCAPTCHA in its free book web page many parameters failed to work.

## Build packgrabber docker image
In the `grabber` directory type 

` docker build -t packtgrabber . `



