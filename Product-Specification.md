# Actors

* **Proponent**: Proposes the talk
* **Administrator**: Approves the talk
* **Employee**: Sorts the rooms (but doesn't take part in the system)
* **Speaker**: Hosts the talk (but doesn't take part in the system)
* **Attendee**: Registers in the avaiable talks (and Coffee Break)
* **Moderator**: Moderates the talks

# Initial Requirements Overview

* Register the talk through a form
* Create a own wiki/website or bio for the talk
* Send notifications through a mail list
* User Roles
* Validate registrations by having fe.up.pt email (and maybe captcha)
* Registration: Name, Mail, Filiation, checkbox: goes to lunch - disables when reaching max-amount (can even show how much slots are left)
* Confirm with email each time they want to make an account change (Change queue or key - confirmed by email: LINK)
 * Users access a link that activates an API request and confirms a request in cache. The link will have to expire eventually.

# User Stories

| Identification  | Description | Details |
| --------------- | --------------- | --------------- |
| [#132310931](https://www.pivotaltracker.com/story/show/132310931) | I, as a proponent, want to be able to submit a talk proposition | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT1.md)
| [#132311011](https://www.pivotaltracker.com/story/show/132311011) | I, as a proponent, want to be able to edit a talk, in order to complete the talk | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT5.md)
| [#132311105](https://www.pivotaltracker.com/story/show/132311105) | I, as a system administrator, want to be able to reject a talk proposition | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT2.md)
| [#132310949](https://www.pivotaltracker.com/story/show/132310949) | I, as a system administrator, want to able to accept a talk proposition | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT3.md)
| [#132310967](https://www.pivotaltracker.com/story/show/132310967) | I, as a system administrator, want to be able to leave the talk on hold, so that the proponent edits it | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT4.md)
| [#132311029](https://www.pivotaltracker.com/story/show/132311029) | I, as system administrator, want to be able to edit a talk, in order to complete it | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT6.md)

4. [ I, as system administrator, want to be able to publish a talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT8.md)
5. [ I, as an employee, want to be able to choose the room for the talk, in order to complete the talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT7.md)<br/>
6. [ I, as employee, want to be able to manage the coffee-break session.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT18.md)
7. [ I, as a user, want to be able to see the other feedback (reviews).](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT16.md)
8. [ I, as a user, want to be able to search for available talks.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT11.md)
9. [ I, as a user, want to be able to sea the history of the talks.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT12.md)
10. [ I, as a user, want to be able to register in a talk, in order to attend it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT9.md)
11. [ I, as attendee, want to be able to re-register in a talk, in order to replace information.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT10.md)
12. [ I, as an attendee, want to be able to delete my registration in the talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT13.md)
13. [ I, as an attendee, want to be able to leave feedback (reviews).](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT15.md)