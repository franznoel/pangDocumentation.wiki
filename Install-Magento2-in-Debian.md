### Install Apache and PHP5.6 in Debian 8

    apt-get -y install apache2
    apt-get -y install curl php5 libapache2-mod-php5 php5-curl php5-intl php5-gd php5-mcrypt php5-xsl php5-mysql

### Install Git

    apt-get install git-core

### Point HTTP and HTTPS configuration to Magento directory

    vim /etc/apache2/sites-available/000-default.conf
    vim /etc/apache2/sites-available/ssl-default.conf

### Set php.ini to
    vim /etc/php5/apache2/php.ini

Change always_populate_raw_post_data = -1

### Install composer

    cd /usr/src
    apt-get install curl php5-cli
    curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer


### Create Secure Keys in Magento Connect

- Get public and private key
- Username: public key
- Password: private key

### Create OAuth2 in Github

- get the client_id
- Set the callback URL to https://commerce.asteriainteractive.com/oauth/token/request


### Git Clone Magento2 
    git clone https://github.com/magento/magento2.git commerce.asteriainteractive.com


### Set permissions
    chmod 777 -R {app,vendor,var,generated,pub}

### Generate Token in Github **given from the URL** after running 
    composer install

Get the URL to generate the token

### Place this inside the directory of the Linux user which manages Magento2
    {
       "github-oauth": {
         "github.com": "<github_oauth_client_id>"
       },
       "http-basic": {
          "repo.magento.com": {
             "username": "<magento_connect_secure_public_key>",
             "password": "<magento_connect_secure_private_key>"
          }
       }
    }