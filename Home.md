*If you edit the wiki let the team know. That way we can all stay up to date.*

# RAD

This document outlines parts of the Rad Remedy project. I think it would be good to have so that people can work concurrently on different parts of the system.

## The Problem

Trans groups want to provide references, but data is hard to organize, keep current, and sync and Trans organizations don't have the time or expertise to do that well.

## Solution 

Capture data from:
PDFs
Webpages
Spreadsheets

Make it searchable, tailored to individual’s
age
location
concerns
sliding scale, HIV status

Make it bookmarkable for future references.
Make it commentable.
Make it watchable(notifications when other individuals comment on it).

## Additional Requirements

Administrators must have the ability to edit and update the data.

The system should be able to update itself. The process of capturing data from webpages must be automated. Importing of new data from spreadsheets should be easy. PDF data should be extracted into spreadsheets by other software.


# Components

It makes sense to break the project into logical components. Parts of the system that under almost all different implementations must or should exists.

## Referral Record Format - Specification used by all components

The Referral Record Format is a set of data fields with their types that outline the data we deal with. It should be used to transfer data from the different components so that we don’t have spaghetti code tailoring to different sources.

## Data Clients - Automatic collection of data

The Data Clients are programs that automate the absorption of data. Examples of these are the scrapers. We can completely automate when and how to run a scraper and update the data we show to our users from them. The data they export should follow the Referral Record Format.

## External Data - CSVs and other data

People in the project will be collecting data. Often these will be csv/spreadsheet, JSON, or SQL files. These propose an interesting problem because their collection and import cannot be completely automated. We can have a Data Client for them though, we just have to be careful. The data structure should follow the Referral Record Format.

## RAD Remedy - Web interface

This the part of the project that takes the aggregated data and exposes it to the user. It is the end product. All other components exists to ease it’s functionality. The data it exposes should follow the Referral Record Format.

## RAD - Referral Aggregator Database

The aggregated database. A place where all the different data should be merged at. The web interface reads from this database. Under different implementations the Data Clients can directly write to it. The data it exposes and imports into it should follow the Referral Record Format.


