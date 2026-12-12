# NTU API

The NTU application provides customers with an all-in-one tool that streamlines the process to construct, validate,
and submit sponsorships of healthcare professionals and healthcare organizations to all the competent state authorities.

During this process and at any stage of it, the NTU API enables customers to exchange NTU data from and to their own information systems, typically their corporate CRM or expense management tools. 

## NTU's Core Entities - Tickets, Attendees and Advantages 

NTU's central entity is called a ticket (`tickets`) where a ticket embodies one of the following ticket types:  
- Declared events (`EVENT`)
- Undeclared events (`UNDECLARED_EVENT`)
- Simple events (`SIMPLE_EVENT`) 
- Contracts (`CONTRACT`)
- Donations (`DONATION`)

All types of tickets have a specific life-cycle but that can very basically be split into two main periods:
- the pre-ticket or **pre-event** stage during which tickets are elaborated, attendees are added, etc. and possibly requiring internal validations steps and/or external submissions to - and validations from - the competent state authorities.
- the post-ticket or **post-event** stage during which attendee presence and billing statuses are entered and expenses are collected.        

All types of tickets refer to a list of `attendees`, where an attendee is categorized as either:
- a health care professional (`HEALTH_PROFESSIONAL`)
- a health care organization (`LEGAL_ENTITY`)
- a collaborator (`COLLABORATOR`), an individual belonging to the customer’s organization
- an influencer (`INFLUENCER`)
- an extra-regulatory non-LEA individual (`OTHER`) 

> Note that an attendee of a ticket is a specific version of that attendee, **only related to and belonging to that ticket**. The same attendee (logically identical) referred to in another ticket is an independent entity: modifying the attendee in one ticket will not update the attendee in the other.    

Attendees are associated to **packages** of `advantages` (an advantage being for example a 40€ meal).
A ticket lists the packages that can be referred to by its attendees (packages must hence be created in the ticket before an attendee can be associated to that package).     

Depending on the life-cycle stage a ticket is in, an attendee can be associated to:   
- either a ***single*** planned package (`planned_packages`) in the pre-event stage
- or ***several*** actual packages a.k.a. expenses (`actual_packages`) during the post-event stage.

![Tickets, attendees and advantages](images/tickets-attendees-advantages.jpg)

> Note that the same package can be assigned to several attendees. The `amount` of each advantage listed by the package applies to each attendee (each attendee has a 40€ meal). If the package is `distributed`, the `amount` of each advantage is equally split among all the attendees assigned to that package (the two attendees of a distributed package with a 40€ meal advantage will each benefit of a 20€ meal).        


### Links Between Tickets

Tickets often define links to other tickets (`ticket_links`). This typically occurs when speakers are contracted to speak during an event and a specific contract ticket is required. 

Contract tickets can either be one-shot, a contract established solely in the context of one specific event, or long-term (annual for example). In the latter case, several events can refer to that speaker and his or her annual contract each time he or she is solicited as a speaker.          

The following diagram illustrates the relations between tickets (including non-ticket links for
simple events) :

![Tickets links](images/ticket-links.jpg)

- For their speakers, `EVENT` tickets refer to 
    - one-shot `CONTRACT` tickets 
    - or to annual `CONTRACT` tickets 
- For their speakers, `SIMPLE_EVENT` tickets refer to
    - one-shot `CONTRACT` tickets 
    - or to annual `CONTRACT` tickets  
    - and to their **simplified declaration** (`declarations`) which is a separate and specific entity type in NTU, not a ticket entity.
- Stand-alone `CONTRACT` tickets, `UNDECLARED_EVENT` tickets and `DONATION` tickets do not refer to any other tickets.  


### Links Between Attendees 

Speakers are always listed as attendees in the ***parent*** ticket (`EVENT` or`SIMPLE_EVENT`) and, obviously, always in their `CONTRACT` ticket as well. 

This is where not only are tickets linked together but so are speaker attendees: The speaker attendee of the `CONTRACT` ticket refers to its counterpart in the corresponding ***parent*** event ticket using the `attendee_link_id` attribute.   


![contract to event ticket link](images/attendee_link_id.jpg)


## Tickets and Related Entities

The definition of the central ticket entity (`tickets`) involves creating links to many other entities that define a ticket's behavior and influences it's life-cycle.




![ticket related entities](images/ticket-related-entities.jpg)





