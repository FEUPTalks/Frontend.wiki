![https://api.codacy.com/project/badge/Grade/8a108820e266473e9a07f12c550b43c5](https://camo.githubusercontent.com/ad9ece9a3fdacb4406c3e93b20d88d70875ee5a4/68747470733a2f2f6170692e636f646163792e636f6d2f70726f6a6563742f62616467652f47726164652f3861313038383230653236363437336539613037663132633535306234336335)

<img align="left" width="100" height="auto" src="https://d13yacurqjgara.cloudfront.net/users/78422/screenshots/1790318/letter-f-logo-template.jpg"> 
> This project was made under Software Engineering Course. We aim to help organizing and managing talks.

<br/>
# Product Vision

## Motivation

<img align="right" width="250px" height="auto" src="http://leadershipmanagement.com.au/wp-content/uploads/2015/11/Motivate-and-Dominate-5-motivation-strategies-to-increase-productivity.png">
Conferences, meetings and other talks are all about people and for people. People getting together, talking, sharing and learning from each other. The best meetings are those where we leave feeling motivated, uplifted, inspired, educated and connected. Behind every meeting is an event organizer working hard to bring many tasks to completion simultaneously. Event organizers are excellent multi-taskers and our function is to make their job easier with a system that will support them, as well as all the attendees.

## Target customers and users

This system is designed for users responsible for organization and management of talks, meetings and other educational events.

## Needs

**FEUP Talks** is an integrated package for event planning. Now you don't have to do things ''the hard way'': 
* responding to emails
* transferring data to spreadsheets
* sending out receipts and chasing the ''techniques'' for help. 
There is no danger of information ‘slipping between the cracks’ which means less mistakes and a better experience for everyone. Our system solves the problems that organizers always face managing such events.

## Product Description

**FEUP Talks** is a system that helps organizing and managing events. It includes a website for event overview and submits. An admin dashboard is later used to control and approve such events. The system supports various functionalities, such as:

* Register the talk through a form;
* Create a own wiki/website or bio for the talk;
* Allow attendees register for a talk and other events (e.g., coffee breaks);
* Validate registrations, limit the number of sign ups for the events;
* Send notifications through a mail list.

## Business Goals

**FEUP Talks** is a unique system that helps organizing and managing events. It provides an integrated solution that takes care of several aspects of event organization, such as registration, scheduling, communication. In this way, the system allows event organizers run their events smoothly, while saving time and energy, and making events more enjoyable for both organizers and attendees.

## Development flow

GitFlow is a branching model for Git, created by Vincent Driessen. It is very well suited to collaboration and scaling the development team. One of the great things about GitFlow is that it makes parallel development very easy, by isolating new development from finished work.

<img src="https://camo.githubusercontent.com/7facaa7091f3550c7fcaac0bebc2fee1fe9489a4/68747470733a2f2f6e616d6574686174746563682e66696c65732e776f726470726573732e636f6d2f323031342f31312f6769742d666c6f772d757064617465642e706e67" align="center" width="50%" height="auto" >

### Development
* New development (new features, non-emergency bug fixes) are built in feature branches;
* Feature branches are branched off of the develop branch, and finished features and fixes are merged back into the develop branch when they’re ready for release;

### Release
* When it is time to make a release, a release branch is created off of develop;
* The code in the release branch is deployed onto a suitable test environment, tested, and any problems are fixed directly in the release branch. 
This `deploy -> test -> fix -> redeploy -> retest cycle` continues until you’re happy that the release is good enough to release to customers;

### Deployment
* When the release is finished, the release branch is merged into master and into develop too, to make sure that any changes made in the release branch aren’t accidentally lost by new development;
* The master branch tracks released code only. The only commits to master are merges from release branches and hotfix branches.
* Hotfix branches are used to create emergency fixes;
* They are branched directly from a tagged release in the master branch, and when finished are merged back into both master and develop to make sure that the hotfix isn’t accidentally lost when the next regular release occurs.
> NOTE: We are currently **not** using hotfix and release branches. However, for this example, we should consider both master and release branches play the same role.
