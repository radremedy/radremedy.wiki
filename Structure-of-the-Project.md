```
├── CONTRIBUTING.md - Info on helping with the project
├── LICENSE - MIT
├── README.md - Get started with the project
├── remedy - Source code
│   ├── api_manager.py - Restful API code
│   ├── bootstrap.py - Upload some initial data
│   ├── config.py - Configuration for the web application
│   ├── data_importer - Component for importing data
│   │   ├── data_importer.py - Main code for importing data
│   ├── get_save_data.py - runs the scrapers
│   ├── rad - Database code base
│   │   ├── db_fun.py - Functions helping with the database
│   │   ├── migrations - Versions for the database
│   │   ├── models.py - The structure of the database
│   │   └── rad.db - SQLite database (will be replaced with PostgreSQL)
│   ├── radremedy.py - Main entry point to running the web app
│   ├── scrapers - Scraper code
│   │   ├── howardbrown.py - Scrapes howardbrown
│   │   ├── parse_helpers.py - Things to help scrapers
│   │   ├── scraper.py - Class that a scraper should subclass
│   ├── search.py - Will control the searching logic
│   ├── static - Static assets
│   │   ├── css - Styles
│   │   │   └── remedy.css - Main look for the website
│   │   ├── fonts - Fonts
│   │   ├── img - Images
│   │   ├── js - Client side code
│   │   └── mockups - The way the website should look like
│   └── templates - Views for the website
├── requirements.txt - Dependencies for the project
└── scripts - Other stuff from the hackathon (will be moved around)
```