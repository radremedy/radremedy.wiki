This outlines how to deploy a code branch to an AWS environment and set it up.

## Prerequisites

If you're unfamiliar with the overall deploment model, [Amazon provides a guide](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_Python_flask.html) which outlines the general process we'll use here.

Note that this will require access to the team's [AWS management interface](https://console.aws.amazon.com/ec2/v2/home). If you do not have access to this interface, contact a team member.

To take any meaningful action, you'll first need to set up a [user account](https://console.aws.amazon.com/iam/home?#users) if you don't already have one. When creating the account, you should check the "Generate an access key for each user" checkbox. Ensure that immediately after creating the user, you download the security credentials file. This file contains the access key and secret access key that is needed by the command-line tools mentioned later. 

Once you have created that user, you must navigate to the account and attach a new user policy. Select the "Administrator Access" policy template and apply the generated policy. This ensures that your user account has sufficient access to perform deployment actions.

You will also need to install the [eb command-line tools](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/usingCLI.html) for deploying to AWS.

### Key Pairs

For SSH access later on, you will need to [create or use an existing key pair](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:sort=keyName). Note that key pairs are region-specific, and therefore the key pair should be generated in the same region in which the environment will reside. 

When creating a key pair, it is important to emphasize that **the credentials can only be downloaded once**. Therefore, if you create a new key pair, it must be shared with other team members so that they also have access to the environment. 

Moreover, *an environment's key pair can only be defined when you initially create the environment*. Changing the key pair requires creating an entirely-new environment, and therefore it is important to configure an environment's key pair with the utmost care.

## Creating an Environment

TODO

## Upgrading an Environment

TODO

## Container and Environment Configuration

The `.ebextensions/app.config` file in the repository lists the necessary configuration actions to take when an environment is created or subsequently updated. This file uses the `yum` package manager to install the `git` package, which is needed to retrieve the `radrecord` module [from its repository](https://github.com/radremedy/radrecord/releases). This file also lists a `01migrate` command, which is executed to perform any necessary database migrations.

Because our root folder contains a `requirements.txt` file, AWS will automatically attempt to install all of the dependencies listed in that file using pip.

TODO: Set config files

### Environment Variables

The application loads up various environment variables and uses them to create the overall configuration used in the application.

These can be defined in the appropriate `.elasticbeanstalk` file mentioned above, which is the preferred place to store them, so they are consistent across deployments. You can also update these through the browser-based interface, but this is not preferred.

- General Variables:
	- `RAD_PRODUCTION` - Indicates that the server is running in production mode (always `1`)
	- `RAD_SECRET_KEY` - The [Flask secret key used to secure sessions](http://flask.pocoo.org/docs/0.10/quickstart/#sessions)
- Email Variables:
	- `RAD_EMAIL_ADDRESS` - The full email address used to send email and to which resource error reports will be submitted (`radremedy@gmail.com`)
	- `RAD_EMAIL_SERVER` - The email server address, which can include a port (`smtp.gmail.com:587`)
	- `RAD_EMAIL_USERNAME` - The username used to connect to the email server (`radremedy`)
	- `RAD_EMAIL_PASSWORD` - The password used to connect to the email server
- Database Variables:
	- `RDS_HOSTNAME` - The hostname of the MySQL database instance
	- `RDS_USERNAME` - The username used to connect to the MySQL database
	- `RDS_PASSWORD` - The password used to connect to the MySQL database
	- `RDS_DB_NAME` - The name of the specific MySQL database being used

## Accessing the Environment

### SSH Access

As previously-mentioned, SSH access is dependent on the key pair defined when the environment is initially created. Amazon provides the following guides for SSHing into the instance:

- [Connect using SSH on Linux](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)
- [Connect using PuTTY on Windows](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)

One important note is the fact that the instance will not always default to the appropriate Python 2.7 installation, and may result in unexpected errors when you attempt to do anything of note. The following commands will ensure that you are working with the appropriate Python version:

```sh
source /opt/python/run/venv/bin/activate
source /opt/python/current/env
```

After executing the first command, your prompt have a `(venv)` prefix, indicating that you are operating within the correct Python environment.

The most current version of the application will be available in `/opt/python/current/app`. The `/opt/python/current/env` file will list out the previously-mentioned environment variables but should not be edited directly.

### Adding an Administrative Account

Once you've SSHed in, you will need to create an initial administrator account. You can do this using the command-line MySQL client available in the environment. Use the following command to connect to the RDS database:

```sh
mysql --host=$RDS_HOSTNAME --port=$RDS_PORT --user=$RDS_USERNAME --password=$RDS_PASSWORD --database=$RDS_DB_NAME
```

From there, the following SQL statement will create an administrative account of "admin" with a password of "testpass" (which after creating, should be changed ASAP):

```sql
INSERT INTO user (username, password, email, admin, active, display_name, date_created)
VALUES ('admin', '$2a$12$NHb/4PVBRktQt9gbHbs.XeLVYoJ8vV4r2DVGCUIUriGZVshRx4zu.', 'radremedy@gmail.com', 1, 1, 'RAD Admin',  UTC_TIMESTAMP());
```

Once that initial admin account has been created, other admins can be created as normal through the application's administrative interface.

### Getting Data In

If you really need some simple resource data for your environment, you can run the scrapers:

```sh
cd /opt/python/current/app
python application.py scrape
```

However, this approach is **not recommended** for any production environments. The scraped data is useful just to have something to show, but the data is too messy to be of much use in a production setting. For production settings, bulk-import CSV files through the administrative interface once you have set up the admin account.

## Future Decision Points/Processes to Document

- What branching strategy to use? Will we have a `production` branch on the main `radremedy` repo from which we'll perform all deployments?
- How to configure the app to be accessible at radremedy.org (and preserve current email forwards)?
- How to delete instances? Do we need to enable termination protection for certain instances?
- How do we take database snapshots and what is our policy for that?
