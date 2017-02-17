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
| [#132311129](https://www.pivotaltracker.com/story/show/132311129) | I, as system administrator, want to be able to publish a talk | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT8.md)
| [#132311055](https://www.pivotaltracker.com/story/show/132311055) | I, as an employee, want to be able to choose the room for the talk, in order to complete the talk | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT7.md)
| [#136207019](https://www.pivotaltracker.com/story/show/136207019) | I, as employee, want to be able to manage the coffee-break session | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT18.md)
| [#132579047](https://www.pivotaltracker.com/story/show/132579047) | I, as a user, want to be able to see the other feedback (reviews) | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT16.md)
| [#132314453](https://www.pivotaltracker.com/story/show/132314453) | I, as a user, want to be able to search for available talks | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT11.md)
| [#132314507](https://www.pivotaltracker.com/story/show/132314507) | I, as a user, want to be able to see the history of the talks | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT12.md)
| [#132311191](https://www.pivotaltracker.com/story/show/132311191) | I, as a user, want to be able to register in a talk, in order to attend it | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT9.md)
| [#132311429](https://www.pivotaltracker.com/story/show/132311429) | I, as attendee, want to be able to re-register in a talk, in order to replace information | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT10.md)
| [#132575535](https://www.pivotaltracker.com/story/show/132575535) | I, as an attendee, want to be able to delete my registration in the talk | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT13.md)
| [#132578599](https://www.pivotaltracker.com/story/show/132578599) | I, as an attendee, want to be able to leave feedback (reviews) | [Link](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT15.md)