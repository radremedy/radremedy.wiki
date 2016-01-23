The [[Home|Home]] page describes the overall aims of the project and its different components. To see how individuals can start working on the code, see the [[Getting Started wiki page|Getting-Started]].

## Contribution Policy and Guidelines

All contributions are subject to [Mozilla Public License v2.0](https://github.com/radremedy/radremedy/blob/master/LICENSE). Under the terms of this License, you represent that you have sufficient rights to grant the rights to your Contributions conveyed by this License.

When working on Python code, please ensure it is consistent with our standards. We use [flake8](https://pypi.python.org/pypi/flake8) to perform linting with a handful of customizations. The rules are outlined in the `setup.cfg` file in the root of the repository. After making changes, you can run the linter using our `check-standards` scripts, also in the root of the repository.

On Windows, there is a batch script:

```sh
check-standards.bat
```

On other environments, we have an equivalent shell script:

```sh
./check-standards.sh
```

Our documentation guidelines for Python code can be viewed at the [[Docstring Policy wiki page|Docstring-Policy]]. JavaScript code should be generally documented using the [JSDoc format](http://usejsdoc.org/). A policy for documenting other types of code has not yet been discussed.

## Overall Status

As of June 2015, we have gone live with the beta version of RAD Remedy and completed the 0.1 release. From this point, we are focusing on further building out the site with:

- More information about providers (such as insurance information, populations served, and the like)
- Expanding the range of available searching options for providers
- Making it easier for users and providers to submit and (in the case of providers) maintain resource information
- More information about users (such as identities and population groups)

We group different enhancements into discrete [milestones](https://github.com/radremedy/radremedy/milestones) to get a rough idea of the order in which these enhancements and others should be implemented.

## Discussion and Documentation 

All discussion about implementation happens over in the [Github issues tracker](https://github.com/radremedy/radremedy/issues?state=open), in [Slack](https://radremedy.slack.com/), and in weekly Google+ hangouts. Please direct all discussions to those places or email the person(s) involved. 

We are using [waffle.io](https://waffle.io/radremedy/radremedy) to track issues in a more visual way, with the following structure:

- **Backlog** for all items that need further clarification _or_ are not slated for the next major milestone.
- **Ready** for all items that are slated for the next major milestone and have not been started.
- **In Progress** should be self-explanatory.
- **Needs Review** is used for all pull requests that have not been reviewed (which, once reviewed, will either need more work, in which case it belongs in **In Progress**, or will be fine, in which case it can be **Done**).
- **Done** should also be self-explanatory.

## Labeling Issues

We also use certain specialized tags to classify the nature of our GitHub issues:

- **[Question](https://github.com/radremedy/radremedy/labels/question)** is used for items which are questions and have not been re-classified or updated as needed.
- **[On Hold](https://github.com/radremedy/radremedy/labels/on%20hold)** is used for closed issues which weren't specifically resolved and may require follow-up later on.
- **[Frontend](https://github.com/radremedy/radremedy/labels/frontend)** is used for items which have a significant effect on the user interface or user experience.
- **[Data Management](https://github.com/radremedy/radremedy/labels/data%20management)** is used for items which have a significant effect on the way data is collected, stored, updated, or retrieved.
- **[Database](https://github.com/radremedy/radremedy/labels/database)** is used for items which typically require some sort of modification to the database schema or require significant changes to how information in the database is queried and modified.
- **[Deployment](https://github.com/radremedy/radremedy/labels/deployment)** is used for items which primarily concern how the application or supplementary services are deployed and configured.
- **[Documentation/Architecture](https://github.com/radremedy/radremedy/labels/documentation%2Farchitecture)** is used for items which aren't user facing, such as ensuring this wiki is updated or that certain areas of the code are cleaned up.
