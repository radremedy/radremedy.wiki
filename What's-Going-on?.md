These are partly to let new people in the project understand what we are working on and to let current tech people know what we will be talking about in our next hangout. 

*Feedback is appreciated*

As of July 2, 2014
=

Ok so here is where we stand. All the code lives under the `remedy` directory. `radremedy.py` is the file that launches the server and handles the application routing. When a user visits a page, say: `/login`, a route handler is fired: `@app.route('/login')`. The function at this handler can perform any business logic, but it has to return something. Most of the time we will return a rendered view from `templates`. These templates are modular pieces that fit together like a puzzle. Any experience with templating or PHP should suffice to understand this. 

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

This is because they should be modular(self standing). They should not know anything about the web application or each other. That way we can for example decide that we want to completely redo how the website works, and use the same database and scrapers in the new website. Or someone can yank out the scrapers and use them for their own purposes.

So if these components don't know about the outside world, how do we use them? At the root of `remedy` there are some other files. These import the components and use their APIs. They are the "middleware".

I have heard the word `middleware` before and I'm not sure if it applies to this situation. It just feels right, ha. So in this page `middleware` is software that takes the APIs from a component and exposes it to our application. Or something like that. 

For example `get_save_data.py` imports the database and scrapers, runs the scrapers, and saves the data to the database. And `bootstrap.py` does something similar, it imports the scrapers, runs them, reads some data from our data dropbox folder and pushes it to the database. See how the `bootstrap.py` and `get_save_data.py` both use the same source for different purposes? [More about these.](https://github.com/radremedy/radremedy/wiki/Bootstrapping-and-Scraping)

*Maybe the different components should be separated into being their own stand alone projects. What do you think? (The consensus is to keep them together). * Except maybe the database for convenience. It depends a lot on the way we decide to do data importing. Before talking about that there is something else I should mention. Remember that some code imports both data from our dropbox folder and scrapers, and pushes it to the database. How does it do this without a bunch of conditional statements to catch the different sources? It is able to do this because we have defined a [common data format](https://github.com/radremedy/radremedy/wiki/RAD-Record-Format). The scrapers return a list of objects that follow this format. The database provides a function to update from an object following this format, and the data importer also exports objects in this format. That way we pass these objects around without cleaning data all over the place.

*As of now this is only done informally in the application. We need to make this formal by having these components export instances of this class. We made a [standalone module](https://github.com/radremedy/radrecord) to do this. This is [one of the issues](https://github.com/radremedy/radremedy/issues/40)*

Now that you better understand what we are doing so far, we need to talk about what we need to do.

Data Policy
==

We need to discuss a data policy. In two different occasions, developers flinched before doing something.

1. When @wilbertom was importing data, he pushed the code, but this code won't work until a `RAD_DATA_BASE` environment variable is set. To have the `bootstrap.py` code work, one must have a copy of the dropbox folder. Not everyone has access to it. One option is to bake the data into the importer or place it on a github repository too. We cannot do this unless we know all data is public. *This might be a non issue depending on how we structure the data importing and updating. More about that on the bottom*.

2. When @AllieDeford wrote the code to have a RESTFul API. She couldn't actually expose the data on the database because she wasn't sure how much she could show.

> I think there definitely needs to be a database discussion, sooner rather than later. I'm not really sure where the best place to have that is, but we (You, me, and Catherine probably) need to decide what kinds of database models we want to have, and what fields those should have. Additionally, we should talk about what is visible via our API to everyone, what is visible with authentication, and what isn't available at all. Once those decisions are made, I can more properly set up the API manager-- it's pretty bare bones right now.

So we need to talk about how much of our data we are willing to expose in raw form and how many of our data sources allow us to expose the data in raw form. So far I think we have permission to expose all data. As @radremedy/owners pointed out, in the future some data source might wish for their raw data to stay private.

> At this point, it can be public. We might come across an org that wants to keep that data proprietary, and if that is the case, then we will just stick that data in a private folder.

Above "raw form" means the actual dropbox folder and in an API.

Yet we need an API for multiple reasons.

1. Avoid other people scraping us.
2. Good karma.
3. Of value to the academic community.
4. Future proof. Say we decide to write a native phone application. How do we get access to the data? The best way would be a RESTFul API.

One solution could be to add a `visible` column to the records in the database. Then in the API only expose the `visible` records. That way if we can't publish some in the future, it would be hidden. And in the phone application scenario add some API authentication to access the private data.

Views
==

Most of the views in the mockups have been implemented, but there might be a redesign. So for now those won't be touched. What could be implemented is their logic. So for example in the `find-a-provider` page. We can make it so that searching actually searches. Right now it's all static.

Models and RAD Record
==

*We need the entire team to agree on the [common record format](https://github.com/radremedy/radremedy/wiki/RAD-Record-Format)*. From this format we can construct the database models. The database has "migrations", so changing them later on wouldn't be a problem. But the less we do this the less code we write. Most of the future depends on this format!

Another thing that can be done in the database is adding other models like `User` or `Settings`. We don't have a formal description of what we want those to be. We can deduce a lot of it from the views though. So:
*We need a plan for the other models*.

Allie started drafting a `User` model.

* Username
* Email
* Gender Identity
* Pronouns
* Password (encrypted some way)
* saved stuff (1 to many to resources table)

Additionally, we should keep track of the reviews each user makes by keeping a list of ids to entries in a `reviews` table. Also `resources` need to have a list of reviews.

Tests
==

We need tests! Better to start writing them *now*! All the individual components should be tested too.

Allie and Wil aren't sure what to test in a web application. Advice from someone more experienced in this domain would be great. Do we test, page loading? Requests context? Templates rendered? Application logic?

Data Flow
==

This is the mother of all decisions from my point of view. What is this about? Well I (@wilbertom) made some assumptions that caused me to loose some time. I assumed that all data scraped would go to the database, and that all csv data would go into the database too. So I did this:

```
  for scraper in scrapers:

        for data_row in scraper.run():
            # TODO: why is the data row sometimes returning {}
            if data_row is not None and data_row != {}:
                new_record, record = get_or_create_resource(database, lazy=False, **data_row)
                database.session.commit()

```

What I neglected to understand was that the data team wants to clean the data by hand before pushing it to production. Also they have data at different states, some ready for production and some still need cleaning.

So we have a billion ways we can accommodate them. Here are a few of my own:

Idea 1
===

> Have a master spreadsheet on Google drive with all the data ready to go. The programs could watch for changes in it. When changes occur, update the database with them.

> This way you guys can edit(the data team), cut and slash the data. After done add it to the spreadsheet. That way my program wouldn't care that the data came from different places. Just that it all follows a common format. I really like this structure, I don't know how practical it is.

Some responses:

> What if we made a slight modification to prevent the "giant file syndrome"? What if it was a folder in google drive containing an unlimited number of spreadsheet files? They could be divided any way that makes sense. Plus, I know google docs has a fairly nice API for reading/writing. The folder can be shared with anyone that the team trusts.


Idea 2
===

> Have an admin view where data can be uploaded. So when an admin like yourself is signed in, he/she can click an upload button, select a spreadsheet complaint to our format and the database gets updated. This style is really good because we can add data little by little without having to keep it all centralized somewhere. The google drive spreadsheet is really nice, but at some point it will be too big for someone to even open it lol. With this structure the "master spreadsheet" is the database and we don't have to worry about that scaling. The bad thing is that it isn't very automated.

Some responses to this one:

> I don't like that relies on a specific person and I think puts too much trust in the users of the system, as opposed to automation. - Allie


Idea 3
===

> Have the scrapers import to the database directly, and have some code to get the spreadsheets from dropbox and update the database. I don't know if dropbox allows this. The bad thing about this scheme is that someone savvy will need to have the "dropbox uploader" in the computer and a way to connect to the server. Unless we place the dropbox folder on the server too. Then we would need an admin view to edit data uploaded by the scrapers or have the scrapers write to dropbox.

These are just some ideas to get the ball rolling. Probably we won't do any of these, but we need to find a workflow that benefits the data team. Also some of these solutions above wouldn't scale very well. Others would require a lot more code with business logic. Others include vendor lockins. Whatever we do decide, let's keep the trade offs in mind.

The reason I feel comfortable implementing any of the ideas above is because we have a common data format. Yup mention that again. It allows our code to be clean, but in order for it to work, every data source must follow it.

