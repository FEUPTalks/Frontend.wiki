## Installation

### Frontend ([Link](https://github.com/FEUPTalks/Frontend))

##### Clone the project

```
$ git clone https://github.com/FEUPTalks/Frontend.git
```

##### Go to the project folder

```
$ cd Frontend
```

##### Install npm packages

```
$ npm install
$ npm start
```
> If the typings folder doesn't show up after npm install please install them manually with:
>
> `npm run typings -- install`

Code changes are automatically updated.  Process can be stoped using CTRL+C.

### Backend ([Link](https://github.com/FEUPTalks/Backend))

##### Clone the project

```
$ git clone https://github.com/FEUPTalks/Backend.git
```

##### Go to the project folder

```
$ cd Backend
```

##### Install dependencies

```
$ go get
$ go install
```

## Start Coding

If you want to start developing, first create a new branch:
```
May branch off from:
develop
Must merge back into:
develop
```

#### Always use develop branch to start branching off. Branching names convention must follow: `develop/name`

```
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

> Replace `myfeature` with your branch name, ex: feat/register

#### When finished developing the feature, ***merge back*** to develop.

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