These are partly to let new people in the project understand what we are working on and to let current tech people know what we will be talking about in our next hangout. 

*Feedback is appreciated*

As of July 22, 2014
=

Ok so here is where we stand. All the code lives under the `remedy` directory. `radremedy.py` is the file that launches the server and handles the application routing. When a user visits a page, say: `/login`, a route handler is fired: `@app.route('/login')`. The function at this handler can perform any business logic, but it has to return something. Most of the time we will return a rendered view from `templates`. These templates are modular pieces that fit together like a puzzle. Any experience with templating or PHP should suffice to understand this. 

`get_save_data.py` imports the database and scrapers, runs the scrapers, and saves the data to the database. And `bootstrap.py` does something similar, it imports the scrapers, runs them, reads some data from our data dropbox folder and pushes it to the database. See how the `bootstrap.py` and `get_save_data.py` both use the same source for different purposes? [More about these.](https://github.com/radremedy/radremedy/wiki/Bootstrapping-and-Scraping) 

Now that you better understand what we are doing so far, we need to talk about what we need to do.

Views
==

The redesign of the site's look is currently being completed. Once that is done, work will begin on turning those mockups into code.

Models
==

Theses are still a work in progress. Up to this point, we have created base models for resources and users. 
Other models that definitely need to be implemented: 
* Reviews
* Comments 
* User settings 

Tests
==

If anyone knows how to create tests for web applications, please let the team know by opening a github issue and letting us know. We will be forever grateful! 

Data Flow
==

A data flow discussion happened at the 7/8 tech hangout, which was furthered in [#50](https://github.com/radremedy/radremedy/issues/50). [AllieDeford](https://github.com/AllieDeford) is currently working implementing a solution via the Dropbox API. 

Discussion and Documentation 
==

All discussion about implementation happens over in the [Github issues tracker](https://github.com/radremedy/radremedy/issues?state=open) and in bi-weekly Google+ hangouts. Please direct all discussions to those places or email the person(s) involved. 

The team has decided on a documentation format for Python code which can be viewed [here](https://github.com/radremedy/radremedy/wiki/Docstring-Policy). A policy for documenting other types of code has not yet been discussed. 