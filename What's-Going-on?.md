As of July 2, 2014
======

Ok so here is where we stand. All the code lives under the `remedy` directory. `radremedy.py` is the file that launches the server and handles the application routing. When a user visits a page, say: `/login`, a route handler is fired: `@app.route('/login')`. The function at this handler can perform any business logic, but it has to return something. Most of the time we will return a rendered view from `templates`. These templates are modular pieces that are fit together like a puzzle. Any experience with templating or PHP should suffice to understand this. 

Behind the scenes this web application is going to be separated into different "components". As of today we have 3.

1. `rad` (Referral Aggregator Database)
2. `data_importer`
3. `scrapers`

See how these each have their own directory in the source code.

```
/remedy
├── data_importer
├── rad
├── scrapers
```

This is because they should be modular(self standing). They should not know anything about the web application of each other. That way we can for example decide that we want to completely redo what the website should do, then we can use the same database and scrapers in the new website. Or someone can yank out the scrapers and use them for their own purposes.

So if these components don't know about the outside world, how to we use them? At the root of `remedy` there are some other files. These import the components and use their APIs. They are the "middleware".

For example `get_save_data.py` imports the database and scrapers, runs them, and saves the data to the database. And `bootstrap.py` does something similar, it imports the scrapers, runs them, reads some data from our data dropbox folder and pushes it to the database. See how the `bootstrap.py` and `get_save_data.py` both use the same source for different purposes?

*Maybe the different components should be separated into being their own stand alone projects. What do you think?* Except maybe the database for convenience. It depends a lot on the way we decide to do data importing. Before talking about that there is something else I should mention. Remember that some code imports both data from our dropbox folder and scrapes, and pushes it to the database. How does it do this without a bunch of conditional statements to catch the different sources? It is able to do this because we have defined a [common data format](https://github.com/radremedy/radremedy/wiki/RAD-Record-Format). The scrapers return a list that follow this format. The database provides a function to update from an object following this format, and the data importer also exports objects in this format. That way we pass these objects around without cleaning data all over the place.

*As of now this is only deduced in the application. We need to make this formal by having these components export instances of this class. We made a [standalone module](https://github.com/radremedy/radrecord) to do this. This is [one of the issues](https://github.com/radremedy/radremedy/issues/40)*

Now that you better understand what we are doing so far, we need to talk about what we need to do.


