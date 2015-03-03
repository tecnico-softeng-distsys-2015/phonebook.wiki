List of Stories for this Sprint:

* Add Person: 
* Add Contact:
* Remove Person:
* Remove Contact: 

Test Case List:

* Add Person:
 * Add a new Person, which name does not already exist - PASS
 * Add a new Person, which name already exists - FAIL
* Add Contact:

 * Add a new contact, with non-existing name and correct number - PASS
 * Add a new contact, with non-existing person
 * Add a new contact, with an existing name for a valid person
* Remove Person
 * Remove a valid person without contacts
 * Remove a valid person with contacts
 * Remove and invalid person
* Remove Contact
 * Remove a valid contact from a valid person
 * Remove a contact from an invalid person
 * Remove an invalid contact from a valid person