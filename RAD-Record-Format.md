## Quick List
* Provider Name - Needed
* Organization
* Street
* City
* State
* Country
* Zip Code
* Phone
* Fax
* URL
* Email
* Description
* Referral Source
* Category Name
* Procedure Type
* Visible - Defaulted to true

The RAD record format defines what a flat record should look like. It's
a unifying format that is used through out the application.

This record is passed around the different components of the application
to keep a consistent data format. Also it is a good model for other people
in the team who are collecting outside data. It gives our data collection some backbone.

For example, when a scraper is run, it returns a list of "RadRecord"s. Then, some
middleware modules take these records and call functions that accept "RadRecord"s. Those 
functions create and save database records from them. That way, the scraper doesn't have to know
know about the database, and the database models aren't structured around the
scrapers.

```
from radrecord import rad_record
```

Use the `rad_record` function to create new records. It allows you to create
objects without specifying all of the fields.
```
>>> r = rad_record('Some Hospital')
>>> r.city is None # True
>>> r2 = rad_record('Other Hospital', city='Chicago', state='Illinois')
>>> r2.city is None # False
```

The rad_record function will return an instance of RadRecord.
```
>>> r3 = rad_record('Vida Sida')
>>> r3.is_valid() # True
>>> r4 = rad_record(None)
>>> r4.is_valid() # False
```
For now, all a record needs to be valid is a name, which is the 
name of the institution or practitioner that is a resource. In the future,
more restrictions might arise. Before being saved to a database or
something similar, a record should be valid.

The procedure type and category name are
optional. They are transformed by the application
into relationships in the database.

If a record is `visible` it will be available to the public in raw form. This means they can export it and use it for their own purposes. Set this to `False` if the data source wants to keep its raw data private.

Underneath the hood, a RadRecord is a Python named
tuple (read the documentation if you aren't familiar
with it). 

```
RadRecord = namedtuple('RadRecord',
                       ('name',
                        'street',
                        'city',
                        'state',
                        'country',
                        'zipcode',
                        'email',
                        'phone',
                        'fax',
                        'url',
                        'description',
                        'source',
                        'category_name',
                        'procedure_type',
                        'visible'))
```