This documents outlines the languages and software tools we use in this project.

## Quick List
* Python 2.7 (Programming Language)
* Flask (Web Framework for Python)
* JavaScript (Programming Language)
* Bootstrap (Web Design Framework)
* jQuery (JavaScript Library)

## Server Side

[Python](python.org/) is a programming language. We use it as our "backend" language. It controls the logic behind the scenes to make the website work. Make sure you are using Python 2.7, as 3.0+ breaks many of the libraries we are currently using. 

[Flask](http://flask.pocoo.org/) is a web framework. It allows us to make a dynamic website easily.

For the database we use [Flask SQLAlchemy](https://pythonhosted.org/Flask-SQLAlchemy/) and [Flask Migrate](http://flask-migrate.readthedocs.org/en/latest/). These are extensions to Flask that facilitate working with databases. SQLAlchemy lets us create Python objects from data in the database and Migrate lets us easily switch to different database version. 

There are also some Scrapers. For these we use Beautifulsoup4 and Requests.

## Client Side

On the client side we use Javascript, [jQuery](http://jquery.com/) and [Bootstrap](http://getbootstrap.com/).

Our primary stylesheet is compiled using [Less](http://lesscss.org/).

Common JavaScript utilities are namespaced in a `window.Remedy` object.

For suggesting different locations and plotting resources on maps, we use the [Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/tutorial).