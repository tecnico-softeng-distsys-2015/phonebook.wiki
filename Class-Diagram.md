The UML class diagram of PhoneBook application:

![Class Diagram for PhoneBook Application](http://yuml.me/ce48ea73)

is obtained from http://yuml.me/diagram/scruffy/class/draw by running:

[DomainRoot]
[PhoneBook]
[Person|name:String]
[Contact|name:String;phoneNumber:Integer]

[DomainRoot]0..1 root - 0..1 phonebook[PhoneBook]
[Person]1..1 person - 0..* contact[Contact]
[Person]0..* person - 0..1 phoneBook[PhoneBook]
