The following diagram shows the co-called Actors of the 121 platform. The Actors are the types of users and systems that interact with the 1212 platform.

The term Actors is part of the Unified Modeling Language (UML). See for more information [this article on Wikipedia](https://en.wikipedia.org/wiki/Actor_(UML)).

[[/images/actors.drawio.png|Actors 121 platform]]

## Description of Stereotypes
- << Person Affected App (PA App) >>: User of the Person Affected App
- << 121 Portal & Aid Worker App (AW App) >>: User of the 121-portal and/or Aid Worker App 
- << role >>: A role that a User can have. A role relates to a set of permissions in the system. A User can have multiple roles. Note that the roles depicted here are default roles. In addition, any custom roles can be created with a custom set of permissions.

## Description of Actors
- User: a human interacting with the Platform
- Person Affected: a User who receives aid in an Aid Program (multiple: People Affected)
- Aid Worker: a volunteer or employee of an NGO involved in the Aid Program
- Administrator: a volunteer or employee of an NGO who technically administers the Platform, such as adding user accounts, resetting the database, etc.
- System: an external information system that interacts with the Platform via an API
- Twilio: an external system used to handle SMS and Whatsapp messages
- Twilio Flex: an external system used to support helpdesks or customer support centers
- EspoCRM: an external system for Customer Relationship Management which can be used in humanitarian aid programs
- Financial Service Provider (FSP): an external system that can deliver (mobile/digital) money and/or (digital) vouchers to People Affected
- Africa's Talking: an FSP operating in Kenya that a.o. can deliver in M-PESA mobile money
- Intersolve: an FSP operating in The Netherlands that a.o. can deliver digital supermarket vouchers
- HelloCash/BelCash: an FSP operating in Ethiopia that a.o. can deliver mobile money
- BoB Finance: an FSP operating in Lebanon that a.o. can deliver cash
- VodaCash: an FSP operating in Democratic Republic of Congo, part of VodaCom