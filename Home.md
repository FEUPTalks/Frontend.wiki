# FEUP Talks Management
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/8a108820e266473e9a07f12c550b43c5)](https://www.codacy.com/app/pedroob221/Frontend?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=FEUPTalks/Frontend&amp;utm_campaign=Badge_Grade)

This project was made under Software Engineering Course. We aim to help organizing and managing events.
Our system includes a website for event overview and submit. An admin dashboard is later used to control and approve such events.

## Setting up the Project

### Installation

#### 1. Clone the project
```
$ git clone https://github.com/RAyres23/LESTeamB.git
```

#### 2. Go to the project folder
```
$ cd LESTeamB
```

#### 3. Install npm packages

```
$ npm install
$ npm start
```
> If the typings folder doesn't show up after npm install please install them manually with:
>
> `npm run typings -- install`

Code changes are automatically updated.  Process can be stoped using CTRL+C.

### Start Coding

If you want to start developing, first create a new branch:
```
May branch off from:
develop
Must merge back into:
develop
```

#### 1. Always use develop branch to start branching off. Branching names convention must follow: `develop/name`

```
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

> Replace `myfeature` with your branch name, ex: feat/register

#### 2. When finished developing the feature, ***merge back*** to develop.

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

## Folder Structure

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

## Actors

* **Proponent**: Proposes the talk
* **Administrator**: Approves the talk
* **Employee**: Sorts the rooms (but doesn't take part in the system)
* **Speaker**: Hosts the talk (but doesn't take part in the system)
* **Attendee**: Registers in the avaiable talks (and Coffee Break/Lanche)
* **Moderator**: Moderates the talks

## Requirements

* Register the talk through a form
* Create a own wiki/website or bio for the talk
* Send notifications through a mail list
* Limit the sign ups for the coffee break (budget overflow?)
* User Roles
* Validate registrations by having fe.up.pt email (and maybe captcha)
* Registration: Name, Mail, Filiation, checkbox: goes to lunch - disables when reaching max-amount (can even show how much slots are left)
* Confirm with email each time they want to make an account change (Change queue or key - confirmed by email: LINK)
 * Users access a link that activates an API request and confirms a request in cache. The link will have to expire eventually.

## States
![state-machine](http://image.prntscr.com/image/25a6318d03384d81a4daa796d0c9b3b0.png)

## User Stories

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