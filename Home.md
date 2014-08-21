*If you edit the wiki let the team know. That way we can all stay up to date.*

# RAD

This document outlines all of the parts of the RAD Remedy project. Each section of the project does or will have its own page, so feel free to browse and learn more about the project! 

## The Problem

LGBTQAI groups often want to provide lists of local references for businesses and healthcare groups that are community allies. Currently, each group creates and maintains their own resource list. These lists are often cumbersome to maintain, and therefore are often out of data or poorly organized. The goal of this project is to create a central database where local organizations can add resources that they know about. Then, they can create a list of resources in their area using their own data and data provided by other people to create a constantly updating list of resources that is easy to maintain. Hopefully, this will result in more complete and up to date resources for every part of this community. 

## Solution

In short, we want to make an application that:

* Captures data from:
	* PDFs
	* Webpages
	* Spreadsheets
* Makes it searchable, tailored to an individual's
	* Age
	* Location
	* Concerns
	* Sliding scale payment
	* HIV status
	* And other factors 
* Makes it bookmarkable for future references
* Makes it commentable/reviewable
* Makes it watchable (notifications when other individuals comment or review on it)
* Allows local organizations to make their own list of resources based on database data

## Additional Requirements

Administrators must have the ability to edit and update the data.

The system should be able to update itself. The process of capturing data from webpages must be automated. Importing of new data from spreadsheets should be easy. PDF data should be extracted into spreadsheets by other software.

# Components

It makes sense to break the project into logical components. Parts of the system that under almost all different implementations must or should exists.

## RAD Record Format - Specification used by all components

The RAD Record Format is a set of data fields with their types that outline the data we deal with. It should be used to transfer data between different components so that each module knows what data format to expect.

## Data Clients - Automatic collection of data

The Data Clients are programs that automate the absorption of data, such as the scrapers. We can completely automate when and how a scraper runs and update the data we show to our users from them. The data they export should follow the RAD Record Format.

## External Data - CSVs and other data

People in the project will be collecting data. Often these will be csv/spreadsheet, JSON, or SQL files. These propose an interesting problem because their collection and import cannot be completely automated. We can have a Data Client for them though, we just have to be careful. The data structure should follow the RAD Record Format.

## RAD Remedy - Web interface

This the part of the project that takes the aggregated data and exposes it to the user. It is the end product. All other components exists to ease its functionality. The data it exposes should follow the RAD Record Format.

## RAD - Referral Aggregator Database

The aggregated database. A place where all the different data should be merged at. The web interface reads from this database. Under different implementations the Data Clients can directly write to it. The data it exposes and imports into it should follow the Referral Record Format.

