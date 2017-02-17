## 3. Product Specification, Requirement Eliciting and User Stories

### 3.1. Actors

* **Proponent**: Proposes the talk
* **Administrator**: Approves the talk
* **Employee**: Sorts the rooms (but doesn't take part in the system)
* **Speaker**: Hosts the talk (but doesn't take part in the system)
* **Attendee**: Registers in the avaiable talks (and Coffee Break)
* **Moderator**: Moderates the talks

### 3.2. Requirements

* Register the talk through a form
* Create a own wiki/website or bio for the talk
* Send notifications through a mail list
* Limit the sign ups for the coffee break (budget overflow?)
* User Roles
* Validate registrations by having fe.up.pt email (and maybe captcha)
* Registration: Name, Mail, Filiation, checkbox: goes to lunch - disables when reaching max-amount (can even show how much slots are left)
* Confirm with email each time they want to make an account change (Change queue or key - confirmed by email: LINK)
 * Users access a link that activates an API request and confirms a request in cache. The link will have to expire eventually.

### 3.3. States
![state-machine](http://image.prntscr.com/image/25a6318d03384d81a4daa796d0c9b3b0.png)

### 3.4. Frontend Package Diagram
<img src="https://github.com/FEUPTalks/Frontend/blob/master/prototype/imagens/Packge_Diagram.png" alt="Drawing" width="580px"/><br/>

### 3.5. Backend Package Diagram
<img src="https://github.com/FEUPTalks/Frontend/blob/master/prototype/imagens/Backend Package Diagram.png" alt="Drawing" width="580px"/><br/>

### 3.6 Class Diagram
<img src="https://github.com/FEUPTalks/Frontend/blob/master/prototype/imagens/Class Diagram.png" alt="Drawing" width="580px"/><br/>

### 3.7. User Stories

1. [I, as a proponent, want to be able to submit a talk proposition.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT1.md)
  1. [ I, as a proponent, want to be able to edit a talk, in order to complete the talk.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT5.md)
2. [ I, as a system administrator, want to be able to reject a talk proposition.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT2.md)
3. [ I, as a system administrator, want to able to accept a talk proposition.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT3.md)
  1. [ I, as a system administrator, want to be able to leave the talk on hold, so that the proponent edits it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT4.md)
  2. [ I, as system administrator, want to be able to edit a talk, in order to complete it.](https://github.com/RAyres23/LESTeamB/blob/master/acceptanceTests/AT6.md)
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