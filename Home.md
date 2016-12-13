# FEUP Talks Management
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/8a108820e266473e9a07f12c550b43c5)](https://www.codacy.com/app/pedroob221/Frontend?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=FEUPTalks/Frontend&amp;utm_campaign=Badge_Grade)

This project was made under Software Engineering Course. We aim to help organizing and managing events.
Our system includes a website for event overview and submit. An admin dashboard is later used to control and approve such events.

## Setting up the Project

### 1. Installation

#### 1.1. Clone the project
```
$ git clone https://github.com/RAyres23/LESTeamB.git
```

#### 1.2. Go to the project folder
```
$ cd LESTeamB
```

#### 1.3. Install npm packages

```
$ npm install
$ npm start
```
> If the typings folder doesn't show up after npm install please install them manually with:
>
> `npm run typings -- install`

Code changes are automatically updated.  Process can be stoped using CTRL+C.

### 2. Start Coding

If you want to start developing, first create a new branch:
```
May branch off from:
develop
Must merge back into:
develop
```

#### 2.1 Always use develop branch to start branching off. Branching names convention must follow: `develop/name`

```
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

> Replace `myfeature` with your branch name, ex: feat/register

#### 2.2 When finished developing the feature, ***merge back*** to develop.

> The --no-ff flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature.

```
$ git checkout develop
Switched to branch 'develop'

$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)

$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).

$ git push origin develop

$ git push origin --delete myfeature
/* This will update github with saying the feature branch was deleted */

```

> Replace `myfeature` with your branch name, ex: feat/register

As for release branch, we will later use that for Jenkins purpose.

### 3. Folder Structure

```
app/
----- components/
---------- home/
--------------- home.component.ts
--------------- home.component.html
---------- other/
--------------- other.component.ts
--------------- other.component.html (optional)
----- assets/
---------- js/
--------------- bootstrap.js
--------------- jquery.js
---------- styles/
--------------- bootstrap.css
--------------- jquery.css
----- shared/
---------- sidebar
--------------- sidebar.component.ts
--------------- sidebar.component.html
----- main.ts
----- app.component.ts
test/
----- something
```

## 3. Product Vision

### 3.1. Motivation

Conferences, meetings and other talks are all about people and for people. People getting together, talking, sharing and learning from each other. The best meetings are those where we leave feeling motivated, uplifted, inspired, educated and connected.
Behind every meeting is an event organizer working hard to bring many tasks to completion simultaneously. Event organizers are excellent multi-taskers and our function is to make their job easier with a system that will support them, as well as all the attendees.

### 3.2. Target customers and users

This system is designed for users responsible for organization and management of talks, meeting and others educational events.

### 3.3. Needs

"FEUP Talks" is an integrated package for event planning. Now you don't have do things ''the hard way'': responding to emails, transferring data to spreadsheets, sending out receipts and chasing the ''techniques'' for help. There is no danger of information ‘slipping between the cracks’ which means less mistakes and a better experience for everyone. Our system solves the problems that always face organizers managing such events.

### 3.4. Product

"FEUP Talks" is a system that helps organizing and managing events. It includes a website for event overview and submits. An admin dashboard is later used to control and approve such events. The system supports various functionalities, such as:
-	Register the talk through a form;
-	Create a own wiki/website or bio for the talk;
-	Allow attendees register for a talk and other events (e.g., coffee breaks);
-	Validate registrations, limit the number of sign ups for the events;
-	Send notifications through a mail list.

### 3.5. Technology

The technologies chosen to develop this product are:

<strong>Angular 2</strong>
<p>Angular turns your templates into code that's highly optimized for today's JavaScript virtual machines giving you all the benefits of hand-written code with the productivity of a framework. Serve the first view of your application on node.js, .NET, PHP and other servers for near-instant rendering in just HTML and CSS. Also paves the way for sites that optimize for SEO. We like dynamic content, so we chose this!</p>

<strong>Go</strong>
<p>Angular turns your templates into code that's highly optimized for today's JavaScript virtual machines giving you all the benefits of hand-written code with the productivity of a framework. Serve the first view of your application on node.js, .NET, PHP and other servers for near-instant rendering in just HTML and CSS. Also paves the way for sites that optimize for SEO. We like dynamic content, so we chose this!</p>
<p>Go and C# both have asynchronous operation built into the language at a low level, making it easy for large groups of people to write asynchronous code. The MongoDB Go driver is probably the best MongoDB driver in existence, and complex interaction with MongoDB is core to Parse. Goroutines were much more lightweight than threads. And frankly we were most excited about writing Go code. We thought it would be a lot easier to recruit great engineers to write Go code than any of the other solid async languages. And also, we've heard cool stuff about this language!</p>

<strong>Jenkins</strong>
<p>Jenkins is an award-winning, cross-platform, continuous integration and continuous delivery application that increases our productivity. Using Jenkins to build and test our software projects continuously will make it easier for us as developers to integrate changes to our project. It also allows us to continuously deliver our software by providing powerful ways to define our build pipelines and integrating with a large number of testing and deployment technologies.</p>

<strong>MySQL</strong>
<p>MySQL is a freely available open source Relational Database Management System (RDBMS) that uses Structured Query Language (SQL).
SQL is the most popular language for adding, accessing and managing content in a database. It is most noted for its quick processing, proven reliability, ease and flexibility of use.</p>

<strong>Karma</strong>
<p>The main goal for Karma is to bring a productive testing environment. The environment being one where we don't have to set up loads of configurations, but rather a place where we can just write the code and get instant feedback from our tests. Because getting quick feedback is what makes us productive and creative.</p>

<strong>Protractor</strong>
<p>It is our end-to-end test framework that usually used for AngularJS applications. Protractor runs tests against our application running in a real browser, interacting with it as a user would.</p>

### 3.6. Business Goals

"FEUP Talks" is a unique system that helps organizing and managing events. It provides an integrated solution that takes care of several aspects of event organization, such as registration, scheduling, communication. In this way, the system allows event organizers run their events smoothly, while saving time and energy, and making events more enjoyable for both organizers and attendees.

### 3.7. Development flow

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

## 4. Product Specification, Requirement Eliciting and User Stories

### 4.1. Actors

* **Proponent**: Proposes the talk
* **Administrator**: Approves the talk
* **Employee**: Sorts the rooms (but doesn't take part in the system)
* **Speaker**: Hosts the talk (but doesn't take part in the system)
* **Attendee**: Registers in the avaiable talks (and Coffee Break/Lanche)
* **Moderator**: Moderates the talks

### 4.2. Requirements

* Register the talk through a form
* Create a own wiki/website or bio for the talk
* Send notifications through a mail list
* Limit the sign ups for the coffee break (budget overflow?)
* User Roles
* Validate registrations by having fe.up.pt email (and maybe captcha)
* Registration: Name, Mail, Filiation, checkbox: goes to lunch - disables when reaching max-amount (can even show how much slots are left)
* Confirm with email each time they want to make an account change (Change queue or key - confirmed by email: LINK)
 * Users access a link that activates an API request and confirms a request in cache. The link will have to expire eventually.

### 4.3. States
![state-machine](http://image.prntscr.com/image/25a6318d03384d81a4daa796d0c9b3b0.png)

### 4.4. User Stories

#### [1. I, as a proponent, want to be able to submit a talk proposition.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT1.md)
#### [2. I, as a system administrator, want to be able to reject a talk proposition.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT2.md)
#### [3. I, as a system administrator, want to able to accept a talk proposition.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT3.md)
#### [4. I, as a system administrator, want to be able to reject a talk, so that the proponent edits it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT4.md)
#### [5. I, as a proponent, want to be able to edit a talk, in order to complete the talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT5.md)
#### [6. I, as system administrator, want to be able to edit a talk, in order to complete it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT6.md)
#### [7. I, as an employee, want to be able to choose the room for the talk, in order to complete the talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT7.md)
#### [8. I, as system administrator, want to be able to accept a talk, in order to publish it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT8.md)
#### [9. I, as a user, want to be able to register in a talk, in order to attend it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT9-10-14.md)
#### [10. I, as attendee, want to be able to re-register in a talk, in order to replace information.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT9-10-14.md)
#### [11. I, as a user, want to be able to search for available talks.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT11.md)
#### [12. I, as a user, want to be able to search for previous talks.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT12.md)
#### [13. I, as an attendee, want to be able to delete my registration in the talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT13.md)
#### [14. I, as an attendee, want to be able to choose to receive (or not) notifications.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT9-10-14.md)
#### [15. I, as an attendee, want to be able to leave feedback (reviews).](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT15.md)
#### [16. I, as a user, want to be able to see the other feedback (reviews).](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT16.md)