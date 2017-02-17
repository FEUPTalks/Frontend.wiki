[![Codacy Badge](https://api.codacy.com/project/badge/Grade/8a108820e266473e9a07f12c550b43c5)](https://www.codacy.com/app/pedroob221/Frontend?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=FEUPTalks/Frontend&amp;utm_campaign=Badge_Grade)

This project was made under Software Engineering Course. We aim to help organizing and managing talks.

## Product Vision

### Product Description

`FEUP Talks` is a system that helps organizing and managing events. It includes a website for event overview and submits. An admin dashboard is later used to control and approve such events. The system supports various functionalities, such as:
-	Register the talk through a form;
-	Create a own wiki/website or bio for the talk;
-	Allow attendees register for a talk and other events (e.g., coffee breaks);
-	Validate registrations, limit the number of sign ups for the events;
-	Send notifications through a mail list.

### Motivation

Conferences, meetings and other talks are all about people and for people. People getting together, talking, sharing and learning from each other. The best meetings are those where we leave feeling motivated, uplifted, inspired, educated and connected.
Behind every meeting is an event organizer working hard to bring many tasks to completion simultaneously. Event organizers are excellent multi-taskers and our function is to make their job easier with a system that will support them, as well as all the attendees.

### Target customers and users

This system is designed for users responsible for organization and management of talks, meetings and other educational events.

### Needs

`FEUP Talks` is an integrated package for event planning. Now you don't have to do things ''the hard way'': responding to emails, transferring data to spreadsheets, sending out receipts and chasing the ''techniques'' for help. There is no danger of information ‘slipping between the cracks’ which means less mistakes and a better experience for everyone. Our system solves the problems that organizers always face managing such events.

### Business Goals

"FEUP Talks" is a unique system that helps organizing and managing events. It provides an integrated solution that takes care of several aspects of event organization, such as registration, scheduling, communication. In this way, the system allows event organizers run their events smoothly, while saving time and energy, and making events more enjoyable for both organizers and attendees.

### Development flow

GitFlow is a branching model for Git, created by Vincent Driessen. It is very well suited to collaboration and scaling the development team. One of the great things about GitFlow is that it makes parallel development very easy, by isolating new development from finished work. 

<img src="https://namethattech.files.wordpress.com/2014/11/git-flow-updated.png" alt="Drawing" width="350px"/><br/>

<strong>How It Works</strong>:
- New development (new features, non-emergency bug fixes) are built in feature branches;
- Feature branches are branched off of the <strong>develop branch</strong>, and finished features and fixes are merged back into the <strong>develop branch</strong> when they’re ready for release;
- When it is time to make a release, a <strong>release branch</strong> is created off of <strong>develop</strong>;
- The code in the <strong>release branch</strong> is deployed onto a suitable test environment, tested, and any problems are fixed directly in the release branch. This <strong>deploy -> test -> fix -> redeploy -> retest</strong> cycle continues until you’re happy that the release is good enough to release to customers;
- When the release is finished, the <strong>release branch</strong> is merged into <strong>master</strong> and into <strong>develop</strong> too, to make sure that any changes made in the <strong>release branch</strong> aren’t accidentally lost by new development;
- The <strong>master branch</strong> tracks released code only. The only commits to <strong>master</strong> are merges from <strong>release branches</strong> and <strong>hotfix branches</strong>.
- <strong>Hotfix branches</strong> are used to create emergency fixes;
- They are branched directly from a tagged release in the master branch, and when finished are merged back into both <strong>master</strong> and <strong>develop</strong> to make sure that the hotfix isn’t accidentally lost when the next regular release occurs.