To get started, first make sure you have [[Python 2.7|The-Stack-(what-we-use-in-the-project)]]
and Git installed on your computer.

The `pip` utility must also be included as part of your Python installation ([included by default as of Python 2.7.9](https://pip.pypa.io/en/stable/installing/)).

If you are on Windows, you may also need to ensure that Python 2.7 is included in your `PATH`. Assuming a default installation location of `C:\Python27\`, both `C:\Python27\` **and** `C:\Python27\Scripts\` must be listed in your `PATH`. Note that PATH changes may not immediately propagate and may require restarting your command prompt session.

## Setup Process

First, [create a fork](https://help.github.com/articles/fork-a-repo/) of the [radremedy repository](https://github.com/radremedy/radremedy) for your own account.

Then, open up a shell with access to Git in the folder containing your GitHub projects:

```sh
# Create a local clone of your fork
git clone https://github.com/<YOUR USERNAME>/radremedy
cd ./radremedy/

# Install the requirements for the project.
# notice we don't install the traditional requirements.txt file
# this is because requirements.txt has requirements needed
# for production only
# This may fail on Windows - if so, see the following section
pip install -r dev-reqs.txt

# Create a blank database if you don't already have one.
# Alternatively, you can use a sample database to get
# started with some pre-filled data - see "Sample Database" 
# further on for more information.
python ./application.py db upgrade

# Run the app.
python ./application.py runserver

```

Then visit [http://localhost:5000/](http://localhost:5000/)

### A Note for Windows Developers

If you attempt to install requirements through the simple `pip install` listed above, you may run into issues with certain packages.

Most notably, py-bcrypt is likely to fail with a C++ compilation error, as it attempts to compile the full package from source. See the following section for an easy resolution.

#### Installing py-bcrypt

The py-bcrypt package may fail when you are attempting to install the requirements. To work around this, you can grab the appropriate [py-bcrypt Win32](https://bitbucket.org/alexandrul/py-bcrypt/downloads) build that is suited to your Python environment (`py_bcrypt-0.4-cp27-none-win_amd64.whl` for 64-bit environments, `py_bcrypt-0.4-cp27-none-win32.whl` for 32-bit environments).

Once that file has been downloaded, you can install it using [wheel](http://legacy.python.org/dev/peps/pep-0427/), like so:

```sh
# First make sure wheel is installed.
pip install wheel

# Then use wheel to install the package.
wheel install <path to wheel file>
```

After doing so, attempt to install the development requirements as normal.

#### Installing MySQL-python

The MySQL-python package may require some additional configuration initially which causes the simple installation to fail. To work around this, grab the appropriate [MySQL-python 1.2.5 Windows binary](http://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python). If you are on a 64-bit Python environment, take care to download the `MySQL-python-1.2.5.win-amd64-py2.7.exe` binary, as a 64-bit environment requires the 64-bit binary. Otherwise, download the `MySQL-python-1.2.5.win32-py2.7.exe` binary. Downloading and executing the wrong file for your environment will give you an error about how Python 2.7 is not installed.

## Runtime Configurations

Looking at the `config.py` file you can see which environment
variables we look at. The key variable is `RAD_PRODUCTION`. 

If `RAD_PRODUCTION` does not exist, the app will not be run in `debug`
mode. If it does exist (`export RAD_PRODUCTION=1`) then the app
will be run in `debug` mode. It's very important to only do this
during development due to security concerns.

If you are working for development, you will most likely not need
to set any environment variables. However, the use of
the Google Maps API or email functionality will require the
configuration of other environment variables, which are outlined
in the [[Deploying the App wiki page|Deploying-the-App#environment-variables]].

## Sample Database

If you want to use a database with some sample data to get started,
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