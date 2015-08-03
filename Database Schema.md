This gives an overview of the overall schema used for the database.

## Resource

This is the main table in which all of the providers/resources are stored.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
id                |Integer        |N    |PK, identity
name              |Unicode(250)   |N    |
organization      |Unicode(500)   |Y    |
description       |UnicodeText    |Y    |
visible           |Boolean        |N    |Default to True
address           |Unicode(500)   |Y    |
latitude          |Float          |Y    |
longitude         |Float          |Y    |
location          |Unicode(500)   |Y    |A short summary of the location for search results
email             |Unicode(250)   |Y    |
phone             |Unicode(50)    |Y    |
fax               |Unicode(50)    |Y    |
url               |Unicode(500)   |Y    |
hours             |UnicodeText    |Y    |
source            |UnicodeText    |Y    |
npi               |Unicode(10)    |Y    |
date_created      |DateTime       |N    |Default to datetime.datetime.utcnow
last_updated      |DateTime       |N    |Default to datetime.datetime.utcnow
date_verified     |Date           |Y    |
submitted_user_id |Integer        |Y    |FK to Users table
submitted_user    |*Relationship* |Y    |Backref as "submittedresources", dynamic
submitted_ip      |Unicode(45)    |Y    |
submitted_date    |DateTime       |Y    |
is_approved       |Boolean        |N    |Default to True, server default to True
categories        |*Relationship* |N/A  |Many-to-many, modeled by ResourceCategory
populations       |*Relationship* |N/A  |Many-to-many, modeled by ResourcePopulation
category_text     |UnicodeText    |Y    |Will be updated to include text of all associated categories/resources on save; used for text searching

## Category

This stores all available categories for resources. A resource can belong to any number of categories.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
id                |Integer        |N    |PK, identity
name              |Unicode(100)   |N    |Unique, included in Resource.category_text generation
description       |UnicodeText    |Y    |
keywords          |UnicodeText    |Y    |Included in Resource.category_text generation
visible           |Boolean        |N    |Default to True
date_created      |DateTime       |N    |Default to datetime.datetime.utcnow
resources         |*Relationship* |N/A  |Many-to-many, modeled by ResourceCategory

## ResourceCategory

This stores the many-to-many relationships between resources and categories.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
resource_id       |Integer        |N    |PK, FK to Resources table
category_id       |Integer        |N    |PK, FK to Categories table

## User

This stores user accounts.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
id                |Integer        |N    |PK, identity
username          |Unicode(50)    |N    |Unique
password          |Unicode(128)   |N    |
email             |Unicode(250)   |N    |
admin             |Boolean        |N    |Default to False
active            |Boolean        |N    |Default to True
default_location  |Unicode(500)   |Y    |
default_latitude  |Float          |Y    |
default_longitude |Float          |Y    |
date_created      |DateTime       |N    |Default to datetime.datetime.utcnow
display_name      |Unicode(100)   |N    |
email_activated   |Boolean        |N    |Default to True on server, False on model
reset_pass_date   |DateTime       |Y    |
email_code        |Unicode(36)    |Y    |
populations       |*Relationship* |N/A  |Many-to-many, modeled by UserPopulation

## LoginHistory

This stores attempted and successful logins.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
id                |Integer        |N    |PK, identity
login_date        |DateTime       |N    |Default to datetime.datetime.utcnow
ip                |Unicode(45)    |N    |
username          |Unicode(50)    |N    |
successful        |Boolean        |N    |
failure_reason    |Unicode(20)    |Y    |

The `failure_reason` is a string value, which, when provided, will be one of the following:
- No User
- Bad Password
- Deactivated
- Not Confirmed

## Population

This stores all available populations for resources and users. A resource or user can belong to any number of populations.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
id                |Integer        |N    |PK, identity
name              |Unicode(100)   |N    |Unique, included in Resource.category_text generation
description       |UnicodeText    |Y    |
keywords          |UnicodeText    |Y    |Included in Resource.category_text generation
visible           |Boolean        |N    |Default to True
date_created      |DateTime       |N    |Default to datetime.datetime.utcnow
resources         |*Relationship* |N/A  |Many-to-many, modeled by ResourcePopulation
users             |*Relationship* |N/A  |Many-to-many, modeled by UserPopulation

## ResourcePopulation

This stores the many-to-many relationships between resources and populations.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
resource_id       |Integer        |N    |PK, FK to Resources table
population_id     |Integer        |N    |PK, FK to Populations table

## UserPopulation

This stores the many-to-many relationships between users and populations.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
user_id           |Integer        |N    |PK, FK to Users table
population_id     |Integer        |N    |PK, FK to Populations table

## Review

This stores reviews that individuals have made for resources.

Column Name       |Type           |Null?|Other Notes
------------------|---------------|:---:|-----------
id                |Integer        |N    |PK, identity
text              |UnicodeText    |N    |
rating            |Integer        |Y    |Scaled from 1-5
intake_rating     |Integer        |Y    |Scaled from 1-5
staff_rating      |Integer        |Y    |Scaled from 1-5
composite_rating  |Float          |Y    |Average of non-null ratings; calculated on save
visible           |Boolean        |N    |Default to True
date_created      |DateTime       |N    |Default to datetime.datetime.utcnow
ip                |Unicode(45)    |Y    |
resource_id       |Integer        |N    |FK to Resources table
resource          |*Relationship* |N    |Backref as "reviews", dynamic
user_id           |Integer        |N    |FK to Users table
user              |*Relationship* |N    |Backref as "reviews", dynamic
is\_old\_review   |Boolean        |N    |Default to False
new\_review\_id   |Integer        |Y    |
old\_reviews      |*Relationship* |N    |Backref as "new_review", dynamic, passively-deleted

When a user leaves a review on a resource and they have already reviewed it, 
the newest review is the one that is used. To this end, `is_old_review` on 
any other reviews is set to true and the `new_review_id` values 
are pointed to this new review.

Similarly, when a user's review is deleted, these values are again updated
to point to the newest visible review left by that user, if there is one.