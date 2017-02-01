## 1. (Action) Where to use it?

FEUPTalks is deployed at http://les16b.fe.up.pt which can be accessed using the Faculty private VPN.

## 2. (Action) Proposing a new talk

To propose a new talk, you will need to click the "+" button located at the top right.

![](http://image.prntscr.com/image/a23e85313c704a819ceea84ad4a8c429.png)

## 3. (Action) Agent Login

By clicking "Agent Login" in the main menu, you will need to enter one of the following credentials to access the system:

```
Administrator
Email: admin@teste.com
Password: adminfeuples16b

Employee
Email: employee1@teste.com
Password: employeefeuples16b

# These credentials can be changed accessing the database directly, using PhpMyAdmin (database user_store, table user)
```

## 4. (Page) Dashboard

![](http://image.prntscr.com/image/c25ae0f83d55434cbed7c2dd3ea20ba1.png)

### 4.1. (Metric) Pending Talks

Talks waiting approval, the state they go right before someone proposes a new one

### 4.2. (Metric) Comments

Comments section refers to feedback gave by the attendees to a certain talk, which are approved by an admin. However, this feature is not yet implemented in the first delivery version.

### 4.3. (Metric) Accepted Talks

Accepted state refers to talks, that were proposed, then accepted by admin and are now waiting a room or informations from the proponent.

### 4.4. (Metric) Waiting Talks

Waiting talks is the final state before going live. Here is when the admin decides *Ready to Go Live* and shows the talk to every visitor.

### 4.5. (Box) Pending Overview

The pending overview shows in a "dashboard-view" a limited number of pending talks, for easier access.

### 4.6. (Metric) Accepted Overview

This graph shows the current workflow of talks waiting over total. For example, if you have 2 waiting talks over 2 in total, this means you are doing a great job as an admin, and nothing is stalling/pending (100%).

## 5. (Page) Pending

This page shows the *total* of pending talks displayed by pages, which can be filtered.

> **TIP**: You can access an individual page of each talk by clicking the title of the talk, inside the table

## 6. (Page) Accepted

Same as section 5, but for another state. (Please refer to sections 4.3 and 4.4)

In this page, you can manage the room for the talks and additional needs (eg coffee break details)

![](http://image.prntscr.com/image/62fa698badcd4c86a42f22f60ae9ddb0.png)

> **TIP**: You can change both fields without having to click the button (going to the next state). Just write in the fields, and click anywhere out of the input.

## 7. (Page) Waiting

This page allows you to send a talk to the main website (live state). When clicking **Go Live** button a dialog will pop up to confirm your action, and show you if all fields of a certain talk are filled. Otherwise, if you click **Cancel**, the talk will be sent to the **Rejected** state.

![](http://image.prntscr.com/image/4c92d477c8a141b1b8efc94659a722c9.png)

## 8. (Page) Live

In this page, all the talks displayed can also be seen by visitors.

## 9. (Page) Archives

Archives belong to the tasks expired or ended. The backend system considers a talk expired (not shown in the main page) when 24 hours have passed from the event date.

> **NOTE**: In the delivery version, the backend only expires talks when restarted. Which means, talks are checked either they are expired or not (state changing) when the engine is starting.