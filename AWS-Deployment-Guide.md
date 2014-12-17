This outlines how to deploy a code branch to an AWS environment and set it up.

## Prerequisites

If you're unfamiliar with the overall deploment model, [Amazon provides a guide](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_Python_flask.html) which outlines the general process we'll use here.

Note that this will require access to the team's [AWS management interface](https://console.aws.amazon.com/ec2/v2/home). If you do not have access to this interface, contact a team member.

To take any meaningful action, you'll first need to set up a [user account](https://console.aws.amazon.com/iam/home?#users) if you don't already have one. When creating the account, you should check the "Generate an access key for each user" checkbox. Ensure that immediately after creating the user, you download the security credentials file. This file contains the access key and secret access key that is needed by the command-line tools mentioned later. 

Once you have created that user, you must navigate to the account and attach a new user policy. Select the "Administrator Access" policy template and apply the generated policy. This ensures that your user account has sufficient access to perform deployment actions.

You will also need to install the [eb command-line interface](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-getting-set-up.html) for deploying to AWS. Note that there are several difference command-line interfaces provided by Amazon, but for the purposes of this guide we'll be going with the **3.x** version.

### Key Pairs

For SSH access later on, you will need to [create or use an existing key pair](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:sort=keyName). Note that key pairs are region-specific, and therefore the key pair should be generated in the same region in which the environment will reside. 

When creating a key pair, it is important to emphasize that **the credentials can only be downloaded once**. Therefore, if you create a new key pair, it must be shared with other team members so that they also have access to the environment.

In addition, a keypair can only be selected when initially setting up the application, so choose your keypair with care.

## Creating and Configuring an Environment

Ensure that you have the Git branch that you want to deploy is checked out/active. Navigate to the root of your `radremedy` repository and execute:

```sh
eb init
```

This will set up the initial application that will contain your environment. You'll then be presented with a series of AWS options. If you already have your AWS key/secret key specified, you can skip over the initial two questions and just use the defaults. After that:

1. For the service region, choose **US East (N. Virginia)**
2. Elect to create a new application. Choose an appropriate application name. You will typically *not* want to use the default - choose something appropriate to the nature of your environment.
3. We're on Python, so indicate yes. Choose **Python 2.7** as the Python version.
4. Elect to set up SSH. Choose the appropriate keypair as mentioned in the prerequisites.

Note that this may attempt to change your `.gitignore` file. This change can be safely discarded because we already ignore the `.elasticbeanstalk` folder.

Now create your environment, using a sufficiently-descriptive name (prefixing your application name with **-env** should be fine):

```sh
eb create *environment-name*
```

This command may take a while. After that's been set up, execute the following command to open up the AWS console for your environment:

```sh
eb console
```

From there, select the "Configuration" option. Navigate down to the "Data Tier" section and create a new RDS DB instance. Use the following options:
- DB Engine: `mysql`
- Master Username: `ebroot`
- Master Password: Choose a sensible password.

Hit Save and wait for the database to be created. This may take a while.

Once that has completed, take note of the endpoint that has been generated. Keep this on hand, as it will be needed shortly.

In addition, open up a Python console and run the following command to get a secret key used to secure session information:

```py
import os
os.urandom(24)
```

Now that we have all of our database information, we need to configure the environment. 

In the console, go to the "Configuration" tab and click the gear next to "Configuration Options".

First of all, under "Static Files", change the directory for the `/static/` virtual path to `remedy/static`, which tells Amazon that the static files are located in the /remedy/static/ subfolder.

You will then need to set up the various environment variables used by the application. Add the following variables:
- RAD_PRODUCTION: '1'
- RAD_SECRET_KEY: '*string generated above*'
- RAD_EMAIL_ADDRESS: 'radremedy@gmail.com'
- RAD_EMAIL_SERVER: 'smtp.gmail.com:587'
- RAD_EMAIL_USERNAME: 'radremedy'
- RAD_EMAIL_PASSWORD: '*email password*'
- RDS_HOSTNAME: '*database hostname from above*'
- RDS_USERNAME: 'ebroot'
- RDS_PASSWORD: '*password generated above*'
- RDS_DB_NAME: 'ebdb'

Click "Save" and wait for the environment to update.

Now that you've configured the database, attempting to access your environment will result in a 500 error because the database doesn't exist.

You can fix this by pushing to the environment. First, configure your Git AWS settings:
```sh
git aws.config
```

After setting this up, you can execute:
```sh
git aws.push
```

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

## Upgrading an Environment

TODO

## Container and Environment Configuration

The `.ebextensions/app.config` file in the repository lists the necessary configuration actions to take when an environment is created or subsequently updated. This file uses the `yum` package manager to install the `git` package, which is needed to retrieve the `radrecord` module [from its repository](https://github.com/radremedy/radrecord/releases). This file also lists a `01migrate` command, which is executed to perform any necessary database migrations.

Because our root folder contains a `requirements.txt` file, AWS will automatically attempt to install all of the dependencies listed in that file using pip.

## Future Decision Points/Processes to Document

- What branching strategy to use? Will we have a `production` branch on the main `radremedy` repo from which we'll perform all deployments?
- How do other people access the same environment?
- How to configure the app to be accessible at radremedy.org (and preserve current email forwards)?
- How to delete instances? Do we need to enable termination protection for certain instances?
- How do we take database snapshots and what is our policy for that?
