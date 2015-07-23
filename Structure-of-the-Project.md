```
├── /remedy/ - Main application code
│   ├── /admin_views/ - Administrator views
│   ├── /auth/ - User authentication, authorization, and password management
│   ├── /data_importer/ - CSV importer utilities
│   ├── /imports/ - Temporary folder for storing user-uploaded CSVs, ignored by Git
│   ├── /rad/ - Database interactions and other utilities
│   │   ├── /migrations/ - Database migrations
│   │   ├── db_fun.py - Utilities for importing resources and categories
│   │   ├── forms.py - Forms used in the application
│   │   ├── geocoder.py - Server-side geocoding functionality
│   │   ├── geo_utils.py - Geography utilities (latitude/longitude conversions, etc.)
│   │   ├── models.py - Database models
│   │   ├── rad.db - SQLite database used in development environments
│   │   ├── resourceservice.py - Utilities for working with resources
│   │   ├── reviewservice.py - Utilities for working with reviews
│   │   └── searchutils.py - Utilities for searching
│   ├── /scrapers/ - Scraper code
│   │   ├── parse_helpers.py - Utilities for use in scrapers
│   │   └── scraper.py - Base class for all scrapers
│   ├── /static/ - Publicly-accessible static content 
│   │   ├── /css/ - Stylesheets
│   │   │ 	└── remedy.less - LESS for client-side styling, minified to remedy.css
│   │   ├── /img/ - Images
│   │   └── /js/ - Client side JavaScript
│   │   		└── remedy.js - Common utilities library, minified to remedy.min.js
│   ├── /templates/ - Views for the website
│   │   ├── /admin/ - Admin-specific templates
│   │   ├── /email/ - Email templates (both HTML and plain-text)
│   │   │   └── email-layout.html - Base template used for all HTML-formatted emails
│   │   └── base.html - Base template used for all views
│   ├── admin.py - Controller for administrative views
│   ├── bootstrap.py - Bootstraps the database with CSV information and scraped data
│   ├── config.py - Configuration for the web application
│   ├── email_utils.py - Utilities for sending email
│   ├── get_save_data.py - Runs all available scrapers
│   ├── pagination.py - Class for setting up pagination
│   ├── radremedy.py - Configures and starts the web application
│   ├── remedy_utils.py - General utilities (client IP retrieval, etc.)
│   └── remedyblueprint.py - Controller for all general-purpose views
├── /scripts/ - Utility scripts for importing data
├── application.py - Main entry point for the application
├── dev-reqs.txt - List of development dependencies
└── requirements.txt - List of production dependencies
```

All functionality in the application flows through `application.py`, which recognizes the following arguments:

- `runserver` - Starts the application through `radremedy.py`
- `db` - Performs database migrations using Alembic (which requires an additional argument such as `migrate`, `upgrade`, or `init`)
- `scrape` - Runs all scrapers through `get_save_data.py`
- `bootstrap` - Imports available CSV information and scraped data through `bootstrap.py`