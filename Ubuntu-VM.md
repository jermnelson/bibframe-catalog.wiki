# Setting up an Ubuntu Server for BIBCAT

## Ubuntu Packages 
These following packages can be installed with the following command:
`sudo apt-get install nginx openjdk-7-jre build-essential python-dev`

*   nginx
    nginx is the web server used for [BIBCAT] development and production.

*   git
    git is the code source code tool used to manage [BIBCAT][BIBCAT] repository 
    hosted on github at [https://github.com/jermnelson/bibframe-catalog][BIBCAT_GITHUB]
  
 *  Java
    To run Fedora Four and Elastic Search requires at least a Java 7 VCM, install either 
    openjdk-7-jre or Oracle's official Java 
        

*   build-esseential

*   python-dev


## Set-up Uncomplicated Firewall
Follow the directions for enabling UFW on the VM. Digital Ocean provides a basic
[tutorial](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server),
[BIBCAT][BIBCAT] requires `ssh` and `www` ports (22, 80 respectively) for 
development and production.

## Create *cataloger* user

### Create Python 3 virtual environment
Login with the **cataloger** user created above and then download the latest 
version of virtualenv from [pypy](https://pypi.python.org/pypi/virtualenv).


1.  [BIBCAT][BIBCAT] 
[BIBCAT]: http://bibcat.org
[BIBCAT_GITHUB]: https://github.com/jermnelson/bibframe-catalog
