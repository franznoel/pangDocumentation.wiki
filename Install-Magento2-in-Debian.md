### Install Apache and PHP5.6 in Debian 8

    apt-get -y install apache2 php-pear curl php5 libapache2-mod-php5 php5-curl php5-dev php5-json php5-intl php5-mcrypt php5-xsl php5-gd php5-mysql php5-cli

Debugging: If pdo_mysql does not work, try adding `pdo.so`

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
    curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer

### Create Secure Keys in Magento Connect

- Get public and private key
- Username: public key
- Password: private key

### Create OAuth2 in Github

- get the client_id
- Set the callback URL to https://<url>/oauth/token/request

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

### Change permissions of /var/www

    usermod -g www-data <username>

### Git Clone Magento2

    git clone https://github.com/magento/magento2.git <magento_2_root_directory>
    cd <root_magento_directory>
    git checkout <version>

    2.1.6

### Set ownership and permissions

    chmod 775 -R {app,pub,var,vendor,generated}

### Check errors

    date; tail -f /var/log/apache2/error.log

### Install magento command line

    chmod u+x bin/magento
    export PATH=$PATH:<magento2_directory>/bin
    source ~/.bashrc

### Test and Execute magento

    magento

    magento setup:install --admin-firstname "First Name" --admin-lastname "Last Name" --admin-user "admin" --admin-email "admin@example.com" --admin-password "password" --db-host "0.0.0.0" --db-name "magento2" --db-user "ftanglao" --db-password "password"


### Generate Token in Github **given from the URL** after running

    composer install

Get the URL to generate the token (optional, if you need to get it.)


### Setup Magento in User Interface

- Do Readiness check, and make sure that everything passes
- Get the IP Address, username, password, and database_name

Note: If you have problems on version loads:

    USE <database_name>
    insert core_config_data (config_id, scope, scope_id, path, value) values (null, 'default', 0, 'dev/static/sign', 0);

### Install Nodejs

    curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
    sudo apt-get install -y nodejs
    sudo apt-get install -y build-essential

    cp package.json.sample package.json
    npm install

### Force install Magento theme

    magento -f setup:static-content:deploy

### Install Blank and Custom Admin UI

    cd app/design/frontend/Magento/blank
    composer install
    cd ../luma
    composer install