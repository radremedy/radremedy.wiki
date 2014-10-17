In order to make the code easier to read, we ask that all developers who work on this project add docstrings
to their work. We aren't asking you to write novels about every function you write, but please observe the following guidelines, which have been adapted from the [original PEP](http://legacy.python.org/dev/peps/pep-0257/) and the [Google style guidelines for Python](http://google-styleguide.googlecode.com/svn/trunk/pyguide.html?showone=Comments#Comments). Both are good resources for further questions. 

## File Headings 
Every file should be headed with a docstring that gives the name of the file and a short description of what the file contains. For example, the following the docstring for the API Manager module. 

```python
"""
api_manager.py 

This module contains functions that manage the RESTful API.
"""
```
## Methods 
Methods that are meant to be used by other modules/files should contain a multi-line docstring that contains a short description of what the function does, a list of all arguments (if any), a description of the return value (if any), and a list of any exceptions the method can raise (if any). For example, 

```python
def foo(bar, baz="Black"):
	"""
	This function does some magic on bar and baz. 

	Args: 
	  bar: a list of things to perform magic on
	  baz: the kind of magic to perform. Defaults to Black

	Returns:
	  A list of things after the magic has been performed. 

	Raises: 
	  NotEnoughMana: occurs when you don't have enough power 
	  	to complete this piece of magic  
	"""
```
Local helper functions and very simple functions only require a single line docstring, though you may write a multi-line one if you wish. For example, 


```python
def short_foo():
	"""This function checks a condition and returns a boolean indicating power level."""
```