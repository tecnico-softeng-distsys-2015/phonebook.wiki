List of Stories/Tasks for this Sprint:

* Add Person: issue [#1](https://github.com/tecnico-softeng-distsys-2015/phonebook/issues/1) Add a person to the PhoneBook application. Receives as input the name of the person to add.
 * Tasks: Develop Application Domain (DML), Implement Add Person Test Suite, Fill domain and service for Add Person Functionality.
* Add Contact: issue [#3](https://github.com/tecnico-softeng-distsys-2015/phonebook/issues/3) Add a contact to the phone book of a person. Receives as input the name of the person and the name and phone number of the contact to add.
 * Tasks: Implement Add Contact Test Suite, Fill domain and service for Add Contact Functionality
* Remove Person: issue [#3](https://github.com/tecnico-softeng-distsys-2015/phonebook/issues/3) Remove the phone book of the given person. All information concerning the person is removed from the application. Receives 
 * Tasks: Implement Remove Person Test Suite, Fill domain and service for Person Contact Functionality
* Remove Contact: issue [#4](https://github.com/tecnico-softeng-distsys-2015/phonebook/issues/4)
 * Tasks: Implement Remove Contact Test Suite, Fill domain and service for Remove Contact Functionality

Test Case Suite List:

* Add Person Test Suite :
 * Add a new Person, which name does not already exist - SUC
 * Add a new Person, which name already exists - INSUC
* Add Contact Test Suite:
 * Add a new contact, with non-existing name and correct number, for a valid person - SUC
 * Add a new contact, with a valid name and phone number, for a non-existing person - INSUC
 * Add a new contact, with a repeated name and valid phone number, for a valid person - INSUC
 * Add a new contact, with a valid name and invalid phone number, for a valid person - INSUC
* Remove Person Test Suite:
 * Remove a valid person without contacts - SUC
 * Remove a valid person with contacts - SUC
 * Remove an invalid person - INSUC
* Remove Contact Test Suite:
 * Remove a valid contact from a valid person - INSUC
 * Remove a contact from an invalid person - INSUC
 * Remove a non-existing contact from a valid person - INSUC

Note: Valid person stands for an existing person. Invalid person stands for a non-existing person. This case is represented by a name that does not have any person associated to.

Sprint Burndown (For each task identify initial estimation in hours, amount of hours of work to be done and member(s) participating in task):
* Develop Application Domain (DML)
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 
* Implement Add Person Test Suite 
 * Estimation - 2 hours
 * Assigned - 
 * Work to be done - 
* Fill domain and service for Add Person Functionality
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 
* Implement Add Contact Test Suite * Estimation - 2 hours
 * Assigned - 
 * Work to be done - 
* Fill domain and service for Add Contact Functionality
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 
* Implement Remove Person Test Suite
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 
* Fill domain and service for Person Contact Functionality
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 
* Implement Remove Contact Test Suite
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 
* Fill domain and service for Remove Contact Functionality
 * Estimation - 1 hour
 * Assigned - 
 * Work to be done - 