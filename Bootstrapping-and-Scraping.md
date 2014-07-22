Our project has two different ways that data can be imported: bootstrapping and scrapping. Bootstrapping is only performed once on each piece of data, during project setup or when new data is added to the system. The scraping phase can be performed multiple times to update the data from the sources.

## Bootstrapping

Most projects have a so called `bootstrapping` phase. This is the phase where a project creates a self-sustaining environment. In data driven projects, we often use it to import some initial data. In our project, we import some static data from spreadsheets and other types of documents. 

## Scraping

Scrapers fetch data from various other sites, mold the data into a form appropriate for this database, and add or update the information. They should be ran periodically so that the data is updated. 
