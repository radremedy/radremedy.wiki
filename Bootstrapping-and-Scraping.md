Our project has two different phases in which data is imported. One of them is bootstrapping and the other is scraping. Bootstrapping is only performed once during project setup. The scraping phase can be performed multiple times to update the data from the sources.

## Bootstrapping

Most projects have a so called `bootstrapping` phase. This is the phase where a project creates a self-sustaining environment. For example: compiled languages, use this step to configure projects to be compiled for the right platforms. Other things might involve creating databases, setting environment variables, downloading assets, creating directories, installing requirements and more.

In Python this is largely unnecessary since it is such a high level language. At least thats the way I feel. However, in data driven projects we often use it to import some initial data. In our project we import some static data from spreadsheets and also run the scrapers. The scrapers don't need to be included in the bootstrapping phase, we do so for pure convenience.

## Scraping

We only have to bootstrap once, the scrapers however are another story. They should be ran periodically so that the data is updated. In the future they will be scheduled during the bootstrapping phase, probably using a cron job. 
