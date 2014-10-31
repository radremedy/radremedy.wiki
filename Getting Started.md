To get started, first make sure you have [[Python 2.7|The-Stack-(what-we-use-in-the-project)]]
and Git installed on your computer.

## A Note for Windows Developers

If you attempt to install requirements through the simple `pip install` listed below, you may run into additional issues installing certain packages.

### Installing MySQL-python

The MySQL-python package may require some additional configuration initially which causes the simple installation to fail.  To work around this, grab the appropriate [MySQL-python 1.2.5 Windows binary](http://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python).  If you are on a 64-bit Python environment, take care to download the `MySQL-python-1.2.5.win-amd64-py2.7.exe` binary, as a 64-bit environment requires the 64-bit binary.  Otherwise, download the `MySQL-python-1.2.5.win32-py2.7.exe` binary.  Downloading and executing the wrong file for your environment will give you an error about how Python 2.7 is not installed.

### Installing py-bcrypt

The py-bcrypt package may also fail when you are attempting to install the requirements.  To work around this, you can grab the appropriate [py-bcrypt Win32](https://bitbucket.org/alexandrul/py-bcrypt/downloads) build that is suited to your Python environment (`py_bcrypt-0.4-cp27-none-win_amd64.whl` for 64-bit environments, `py_bcrypt-0.4-cp27-none-win32.whl` for 32-bit environments).

Once that file has been downloaded, you can install it using [wheel](http://legacy.python.org/dev/peps/pep-0427/), like so:

```sh
# First make sure wheel is installed.
pip install wheel

# Then use wheel to install the package.
wheel install <path to wheel file>
```

## Setup Process

```sh
# Copy the project into your computer.
# Optionally, fork your own copy of the code and work from there
git clone https://github.com/radremedy/radremedy
cd ./radremedy/

# Install the requirements for the project.
# notice we don't install the traditional requirements.txt file
# this is because requirements.txt has requirements needed
# for production only
pip install -r dev-reqs.txt

# Create the database if you don't already have one.
# Alternatively, you can use a sample database to get
# started with some pre-filled data - see "Sample Database" 
# further on for more information.
python ./application.py db upgrade

# Load some data into the database.
# For now, only run this if you have a copy of our data folder.
python ./application.py bootstrap

# If you don't, you still can get some data from the scrapers.
# The bootstrap command will run the scrapers too after the first time, 
# so you can run these scrapers to update data.
python ./application.py scrape

# Run the app.
python ./application.py runserver

```

Then visit [http://localhost:5000/](http://localhost:5000/)

## Runtime Configurations

Looking at the `config.py` file you can see which environment
variables we look at. Currently, we look at 2 variables: `RAD_PRODUCTION`
and `RAD_DATA_BASE`. 

If `RAD_PRODUCTION` does not exist, the app will not be run in `debug`
mode. If it does exists(`export RAD_PRODUCTION=1`) then the app
will be ran in `debug` mode. It's very important to only do this
during development due to security concerns. In the future, more
configurations will be added for database users and passwords.

Another environment variable that we look for is `RAD_DATA_BASE`.
This variable must be set to the base of the directory containing
a copy of our folder on Dropbox. In the future it
might be in a separate repository. We use this to populate the database
during a bootstrapping phase, which only has to be run once.

On my computer, I set the variable like this:

```sh
echo export RAD_DATA_BASE="/home/wil/Data/Trans" >> ~/.bashrc
```

## Sample Database

Alternatively, if you want to use a blank database to get started,
see the [rad-dev-db repository](https://github.com/radremedy/rad-dev-db),
which provides a database with sample/dummy data.

## Altering the Models

If you want to change something in the database models, you have to modify
the `models.py` file. The models are defined using
[Flask-SQLAlchemy](http://pythonhosted.org/Flask-SQLAlchemy/).
When you are done making changes, run the database migration.
This makes it so that you can undo your changes to the database without
breaking it.

```sh
python ./application.py db migrate -m "Adding a new database column."
python ./application.py db upgrade
```

Other people running your fork will only have to run `upgrade`,
because you already created the migration.

```sh
python ./application.py db upgrade
```