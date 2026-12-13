# NTU API

The NTU application provides customers with an all-in-one tool that streamlines the process of defining/validating sponsorships of healthcare professionals and submitting them to all the competent authorities.

During this process and at any stage of it, the NTU API enables customers to exchange NTU data from - and to - their own information systems, typically their corporate CRM or expense management tools. 

The objective of this document is to complement the official OpenAPI (Swagger) documentation of the API: 
- by providing a general presentation of the concepts and relationships of NTU's business domain and how they relate to the API's entities, 
- by highlighting and detailing some aspects deemed as more complex.  


## NTU's Core Entities - Tickets, Attendees and Advantages 

NTU's central entity is called a ticket (`tickets`) where a ticket embodies one of the following ticket types (`type`):  
- Declared events (`EVENT`)
- Undeclared events (`UNDECLARED_EVENT`)
- Simple events (`SIMPLE_EVENT`) 
- Contracts (`CONTRACT`)
- Donations (`DONATION`)

All types of tickets have a specific life-cycle but that can be coarsely split into two main periods:
- the pre-ticket or **pre-event stage** during which tickets are elaborated, attendees are added, etc. and possibly requiring internal validations steps and/or external submissions to - and validations from - the competent authorities.
- the post-ticket or **post-event stage** during which attendee presence and billing statuses are entered and expenses are collected.        

All types of tickets refer to a list of `attendees`, where an attendee is categorized (`category`) as either:
- a health care professional (`HEALTH_PROFESSIONAL`)
- a health care organization (`LEGAL_ENTITY`)
- a collaborator (`COLLABORATOR`), an individual belonging to the customer’s organization
- an influencer (`INFLUENCER`)
- an extra-regulatory non-LEA individual (`OTHER`) 

> Note that an attendee of a ticket is a specific version of that attendee, **only related to and belonging to that ticket**. The same attendee (logically identical) referred to in another ticket is an independent entity: modifying the attendee in one ticket will not update the attendee in the other.    

Attendees are associated to **packages** of **advantages** (an advantage being for example a 40€ meal).
A ticket lists the packages that can be referred to by its attendees (packages must hence be created in the ticket before an attendee can be associated to that package).     

Depending on the life-cycle stage a ticket is in, an attendee can be associated:   
- either to a ***single*** planned package (`planned_packages`) and its planned advantages (`planned_advantages`) in the **pre-event stage**
- or to ***several*** actual packages a.k.a. expenses (`actual_packages`) and its actual advantages (`actual_advantages`) during the **post-event stage**.

![Tickets, attendees and advantages](images/tickets-attendees-advantages.jpg)

> Note that the same package can be assigned to several attendees. The `amount` of each advantage listed by the package applies to each attendee (each attendee has a 40€ meal). However, if the package is `distributed`, the `amount` of each advantage is equally split among all the attendees assigned to that package (the two attendees of a distributed package with a 40€ meal advantage will each benefit of a 20€ meal).        


### Links Between Tickets

Tickets often define links to other tickets (`ticket_links`). This typically occurs when speakers are contracted to speak during an event and a specific contract ticket is required. 

Contract tickets can either be one-shot, a contract established solely in the context of one specific event, or long-term (annual for example). In the latter case, several events can refer to that speaker and his or her annual contract each time he or she is solicited as a speaker.          

The following diagram illustrates the relations between tickets (including non-ticket links for
simple events) :

![Tickets links](images/ticket-links.jpg)

- For their speakers, `EVENT` tickets can refer to one-shot `CONTRACT` tickets or to long-term `CONTRACT` tickets 
- For their speakers, `SIMPLE_EVENT` tickets can also refer to one-shot `CONTRACT` tickets or to annual `CONTRACT` tickets and to their **simplified declaration** (`declarations`) which is a separate and specific entity type in NTU, not a ticket entity.
- Stand-alone `CONTRACT` tickets, `UNDECLARED_EVENT` tickets and `DONATION` tickets do not refer to any other tickets.  


### Links Between Attendees 

Speakers are always listed as attendees in the ***parent*** ticket (`EVENT` or`SIMPLE_EVENT`) and in their `CONTRACT` ticket as well. 

This is where not only are tickets linked together but so are speaker attendees: The speaker attendee of the `CONTRACT` ticket refers to its counterpart in the corresponding ***parent*** event ticket using the `attendee_link_id` attribute.   


![contract to event ticket link](images/attendee_link_id.jpg)


## Tickets and Related Entities

The definition of NTU's central ticket entity (`tickets`) involves creating links to many other entities that define a ticket's behavior and determine its life-cycle.

![ticket related entities](images/ticket-related-entities.jpg)

### Operations, Workflows and Validators

Beyond their basic types (`EVENT`, `SIMPLE_EVENT`, etc.), tickets in NTU are further qualified by the following two closely related elements: 
- A ticket ***operation*** (`operations`), a customer defined **sub-type** of a particular ticket's basic type. 
- And a ***workflow*** (`workflows`), a customer defined process (termed *flux* in the French NTU UI) also associated to particular ticket's basic type and that defines the required number of validation steps of a ticket in NTU.

A very simple example could be the need to represent impromptu meals that inherently require no validation steps in NTU. This would involve the following steps:
1. Defining an *"Impromptu Lunch"* ***operation*** associated to tickets of ***type*** `UNDECLARED_EVENT`,
2. And defining a *"No validation"* ***workflow*** also associated to tickets of ***type*** `UNDECLARED_EVENT` and for which no validation steps are required at all.

> Note that in the previous example, both the *"Impromptu Lunch"* ***operation*** and the *"No validation"* ***workflow*** have been associated to the same `UNDECLARED_EVENT` ***ticket type***. This *triplet* { **ticket type**, **operation**, **workflow** } must exist when creating a ticket, the API will reject the creation request otherwise.       

Operations, workflows and the type of ticket they are associated to are **customer defined** and configured via NTU's administration interface.    

An NTU validation workflow defines at most two validation steps (possibly none): `validator_1` and `validator_2`.
Validators are NTU users (`users`) that are expected to have the corresponding `roles` (`validator_1` and/or `validator_2`) for the tickets in which they are designated as a validator.

Ticket validators can evolve during a ticket's life-cycle. When creating or updating an event, the API ensures that the specified number of validators is consistent with the ticket's workflow, that the validator users exist and have the required roles.    

### Ticket Initiator and Allocations

A ticket always specifies its **initiator** which is an NTU user (`users`) that must have the `initiator` role (`role`. Ticket initiators can evolve during a ticket's life-cycle.

Users are also **customer defined** and configured via NTU's administration interface.   

The initiator of a ticket is the user that works on and manages that ticket throughout its life-cycle. For that user to actually see and have access to his or her tickets, ticket and user allocations (`allocations`) must be consistent with each-other. 

Allocations (`allocations`), or what can be generically termed as sectorizations, are **customer defined** 'sectors' specific to each customer's organization. NTU provides nine types of 'sectors' that a customers can use to sectorize their users and their tickets (in the previous diagram they have been represented as a whole (**[allocations]**):
1.	`identities` (*entités*) 
2.	`therapeutic_areas` (*aires thérapeutiques*)
3.	`products` (*produits*)
4.	`regions` (*régions*)
5.	`sectors` (*secteurs*)
6.	`units` - in the sense of department - (*services*) 
7.	`networks` (*réseaux*)
8.	`ugas` (*Unités de Gestion Administrative*)
9.	`zones` (*zones*)

When creating or updating a ticket, for all non-empty 'sectors' defined by that ticket, its initiator must share at least one of the values of that sector. 

For example, if the ticket is assigned to an **'a'** and **'b'** `unit` and to a **'c'**, **'d'** and **'e'** `network` then a user assigned to the **'b'** `unit` and the **'e'** and **'f'** `networks` is accepted as an initiator. Whereas if that user were not assigned to the **'b'** `unit`, the creation or update of the ticket would be rejected by the API.          

| Entity | Unit | Network | ... |
|--------|------|---------|-----|
| ticket | **'a'**, **'b'** | **'c'**, **'d'**, **'e'** | ... |
| user 1 | **'b'** | **'e'**, 'f' | ... |
| user 2 | 'g' | **'e'**, 'f' | ... |


### CRM Users: Managers and Approvers

CRM users (`crm_users`) play no functional role per-se in NTU. They do however provide the customer with information from their CRM, notably defining who in their CRM (`responsibilities`) has approved (`APPROVER`) a ticket and who manages it (`MANAGER`).

Users are **customer defined** and configured via NTU's administration interface.   

__TODO__: Not clear for me whether CRM users play no role at all in NTU other than an informative one? 

### Ticket Life-Cycle

<br>
<br>
---

### TODO

- **cross-system identifiers** (`external_id`, etc.): Cross-system identifiers are required to identify entities across the customer's information systems (CRM, SAP Concur, SAP, etc.). NTU provides place-holders (`external_id`, etc.). On the conditions that the external_id is correctly assigned when an entity is created in NTU, is **stable** and consistently used throughout all the customer's data-sources, using the external_id perfectly meets the cross-system identifier requirement.




