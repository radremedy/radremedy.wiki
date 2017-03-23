This document outlines how the application is deployed and maintained using WebFaction.

The information for accessing SSH and SFTP is available in the [WebFaction control panel](https://my.webfaction.com/) as the `radremedy` user.

## Application and Directory Structure

This application runs using WSGI under Apache.

The files for the application are available in `/home/radremedy/webapps/radprod`, which has the following points of interest:

- `/home/radremedy/webapps/radprod/wsgi.py` is the WSGI script executed for the application.
- `/home/radremedy/webapps/radprod/apache2/bin` contains scripts for working with the Apache server.
- `/home/radremedy/webapps/radprod/apache2/conf/httpd.conf` contains the Apache configuration.
- `/home/radremedy/webapps/radprod/radprod` is the root of the application and is actually a checked-out copy of our main GitHub repository.

## Environment Variables

Our configuration files attempt to read from OS environment variables. The WSGI process runs as a separate user, and therefore environment variables set for the standard `radremedy` user will not be respected. Consequently, the following environment variables are set in the `wsgi.py` script:

- RAD_PRODUCTION: '1'
- RAD_BASE_URL: 'https://radremedy.org'
- RAD_SECRET_KEY: '*secret key*'
- RAD_EMAIL_ADDRESS: 'info_radremedy'
- RAD_EMAIL_SERVER: 'smtp.webfaction.com:587'
- RAD_EMAIL_USERNAME: 'info@radremedy.org'
- RAD_EMAIL_PASSWORD: '*email password*'
- RAD_DB_HOSTNAME: 'localhost'
- RAD_DB_USERNAME: 'radremedy'
- RAD_DB_PASSWORD: '*database password*'
- RAD_DB_NAME: 'raddb'
- RAD_MAPS_SERVER_KEY: '*server-side API key*'
- RAD_MAPS_CLIENT_KEY: '*client-side API key*'

When performing database migrations, the `RAD_PRODUCTION`, `RAD_DB_HOSTNAME`, `RAD_DB_USERNAME`, `RAD_DB_PASSWORD`, and `RAD_DB_NAME` environment variables are used in your own session to ensure that the proper database is upgraded. Because of that, these variables will need to be set and exported in the radremedy user's `$HOME/.bash_profile`.

In addition, the following line needs to be present in the `.bash_profile` to ensure that the appropriate version of Python will be used:
```sh
alias python=python2.7
```

Note that any changes to this file require logging out and logging back in to take effect.

The secret key is used to generate secure session information, and a suitable key can be generated using the following Python commands:

```py
import os
os.urandom(24)
```

## Upgrade Process

Upgrading the application currently uses the following process:

```sh
# Navigate to the root of where the files are stored
cd /home/radremedy/webapps/radprod/radprod

# Pull from the GitHub repository
git pull

# Install any necessary dependencies
pip install -r requirements.txt

# Ensure any database migrations are properly applied
python application.py db upgrade

# Restart the WSGI process
cd /home/radremedy/webapps/radprod/apache2/bin
./restart
```

## Accessing Logs

The Apache access and error logs are available at `/home/radremedy/logs/user`. Errors are also output to stderr when `RAD_PRODUCTION` is set to 1.

In addition, Python errors are tracked in a separate log file at `/home/radremedy/python.log`.

## Cron Jobs

At the moment, we have a single cron job responsible for calculating review aggregates (per resource, per associated identity of the reviewing user(s)). This runs every 10 minutes and invokes the [/scripts/calculate_review_aggregates.sql](https://github.com/radremedy/radremedy/blob/master/scripts/calculate_review_aggregates.sql) script to clear out existing aggregates and refresh the data with updated calculations.

## Initial Setup

Hopefully we won't have to do this ever again, but here's the process used to set the environment up initially.

Some of the initial setup is handled by a `/home/radremedy/create-radprod-environment.sh` script, which is based on a [guide on the WebFaction Community](https://community.webfaction.com/questions/12718/installing-flask/12719). This script not only creates the `wsgi.py` file needed to run the application, but also the `httpd.conf` file used to configure Apache.

To prevent us from unintentionally hosing our environment, this script just exits initially and so that line must be removed to re-deploy.

### Setting Up the Database

In the [WebFaction control panel](https://my.webfaction.com/):

- Databases tab -> Databases section -> Add new database
- Database type: MySQL
- Database name: raddb
- Database owner: Create a new MySQL user
- New user: radremedy
- Password: *random password*

### Setting Up the Application

In the [WebFaction control panel](https://my.webfaction.com/):
- Domains/Websites tab -> Applications section -> Add new application
- Name: radprod
- App category: mod_wsgi
- App type: mod_wsgi 4.2.8/Python 2.7

To start the application:
- Domains/Websites tab -> Websites tab -> Edit the default website
- Contents: Remove existing htdocs application (*Note: may not need to be performed again*)
- Contents: Add an application -> Reuse an existing application -> radprod

### Configuring the Application:

This part requires you to [connect using SSH](https://docs.webfaction.com/user-guide/access.html#connecting-with-ssh).

First, ensure that the needed Python alias and environment variables are configured in your `.bash_profile` as outlined above. Once that has happened, sign out and sign back in for them to take effect.

Now it's time to create the radprod environment, using the aforementioned `create-radprod-environment.sh` script. Before running this script, if you are changing any of the properties (such as the database name or password), you will need to edit this script to include them. This script creates the `wsgi.py` file, which needs to set all of the appropriate environment variables.

```sh
cd $HOME

# Create the initial WSGI structure
./create-radprod-environment.sh

# Restart Apache
/home/radremedy/webapps/radprod/apache2/bin/restart

# Ensure any files from the template app aren't around
cd /home/radremedy/webapps/radprod/radprod
rm *.py
rm *.pyc

# Get the code checked out
git clone git://github.com/radremedy/radremedy.git .

# Get pip and other dependencies installed
mkdir -p $HOME/lib/python2.7
easy_install-2.7 pip
pip2.7 install --user -r requirements.txt

# Set up the database
python application.py db upgrade

# Restart Apache
/home/radremedy/webapps/radprod/apache2/bin/restart

# Connect to MySQL to create an admin account
# Alternatively, you can use phpMyAdmin, the link for which is available in the control panel
mysql --host=$RAD_DB_HOSTNAME --user=$RAD_DB_USERNAME --password=$RAD_DB_PASSWORD --database=$RAD_DB_NAME
```

Once you're connected to MySQL, the following statement will seed in the admin account with a password of "testpass":

```sql
INSERT INTO user (username, password, email, admin, active, email_activated, display_name, date_created)
VALUES ('admin', '$2a$12$NHb/4PVBRktQt9gbHbs.XeLVYoJ8vV4r2DVGCUIUriGZVshRx4zu.', 'radremedy@gmail.com', 1, 1, 1, 'RAD Admin',  UTC_TIMESTAMP());
```

Once the admin account has been configured, you should go in and change the password. From there, you can upload some CSV files through the Admin interface to get some data in.

Finally, to ensure that Gmail recognized our IP address for sending email, I had to open up `lynx` and manually sign-in to the `radremedy@gmail.com` Gmail account from the server.

## Future Areas of Development

- Configuring the application to run within [a virtual environment](http://theneum.com/blog/webfaction-virtualenv-how-to/)
- Putting up a "Server Maintenance" page when performing upgrades
- Getting a backup scheme in place
