# Getting Started

To get started, first make sure you have [[Python 2.7|The-Stack-(what-we-use-in-the-project)]]
and Git installed on your computer.

```
# Copy the project into your computer.
# Optionally, fork your own copy of the code and work from there
git clone https://github.com/radremedy/radremedy
cd ./radremedy/

# Install the requirements for the project.
pip install -r requirements.txt
cd ./remedy

# Create the database if you don't already have one.
# Alternatively, you can use a sample database to get
# started with some pre-filled data - see "Sample Database" 
# further on for more information.
python ./radremedy.py db upgrade

# Load some data into the database.
# For now, only run this if you have a copy of our data folder.
python ./bootstrap.py

# If you don't, you still can get some data from the scrapers.
# The bootstrap command will run the scrapers too after the first time, 
# so you can run these scrapers to update data.
python ./get_save_data.py

# Run the app.
python ./radremedy.py runserver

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

```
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

```
python ./radremedy.py db migrate
python ./radremedy.py db upgrade
```

Other people running your fork will only have to run `upgrade`,
because you already created the migration.

```
python ./radremedy.py db upgrade
```