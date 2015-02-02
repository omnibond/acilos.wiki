[Acilos](http://www.acilos.com), your private social valet - This app allows you to interact with social networks. Acilos can run locally or in the cloud and is accessible via desktop and mobile with a responsive interface. Thank you for choosing to be a part of acilos, we appreciate your support.

# Getting Started

[Getting Started](http://www.acilos.com/getting-started/)

To get started using the app there are few requirements and steps. You will need to install the following:

0) Java 1.6 - issues have been reported using 1.7 so for best results use `apt-get install openjdk-6-jdk`

1) Apache/HTTPD - `apt-get install apache2` or `apt-get install httpd`

2) Install PHP and dependencies `apt-get install php5-cli` && `apt-get install php-curl`

3) Download and Install Composer [Linux/Unix/OSX](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) [Windows](https://getcomposer.org/doc/00-intro.md#installation-windows)

4) Download the acilos [tarball](https://github.com/omnibond/acilos/releases)

5) Untar/install in project code in a location so that the apache document root points at PATH/acilos/src

6) From the acilos directory, run - make install - to download other dependencies, including DojoToolkit, nerveTattoo ES Client, AWS-client, and others. 

7) From the acilos/src directory run - sudo sh start.sh - which will set up the data mining cronjobs, the cronManager shell scripts, start elasticsearch, and give all subsequent files and folders permissions.

8) Go to main domain page (http://YourDomain.com/) and you will be taken to the credentials page where you can follow our walkthroughs on setting up developer apps and adding in their key/secrets to the credentials page. After that is done you will be taken to login.php where you should log in normally with your account and begin using the app.

Setting up apps is the most laborious part of the installation procedure and some services to require you to add a phone number. Any number of apps can be added initially (from 1-4) and more can be added from within the app from the settings->manage accounts tab. Please follow our [walkthrough](http://www.acilos.com/apphelp) for a more in depth guide of this process

# Amazon Instances
Acilos is also available to install as an AMI from the Amazon AWS console that will launch the app on a t1.micro instance from your AWS Console. The Images are still in Beta and are updated frequently.

Current Image on Amazon: 

Name: AcilosBeta4

ID: ami-8faabbe6

Description: acilos beta 4 ready to run image
