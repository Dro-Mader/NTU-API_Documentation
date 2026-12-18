---
title: "NTU API Documentation V1.02"
date: "2026-12-18"
documentclass: scrartcl
fontsize: 13pt
header-includes:
  - \usepackage{float}
---

<br/>
<br/>
<br/>

# NTU API

In the context of the French Benefits Regulation *(Loi d’encadrement des avantages, or LEA*), the NTU application provides customers with an all-in-one tool that streamlines the process of defining, submitting and disclosing benefits granted to healthcare professionals to competent authorities.

During this process and at any stage of it, the NTU API enables customers to exchange NTU data from - and to - their own information systems, typically their corporate CRM or expense management tools. 

The objective of this document is to **introduce** and **complement** the official OpenAPI (Swagger) documentation of the API: 

- **Introduce**: provide a general presentation of the main concepts and relationships of NTU's business domain and how they map to API entities.
- **Complement**: highlight and detail some aspects of the API that are not self-explanatory.  


## NTU's Core Entities - Tickets, Attendees and Advantages 

### Tickets

NTU's central entity is called a ticket (`tickets`) where a ticket embodies one of the following ticket types (`event_type`):  

- Declared events (`EVENT`): *évènements déclarés* 
- Undeclared events (`UNDECLARED_EVENT`): *évènements non-déclarés*
- Simple events (`SIMPLE_EVENT`): *évènements simplifiés*
- Contracts (`CONTRACT`): *contrats*
- Donations (`DONATION`): *donations*

Each type of ticket has a specific life-cycle but the life of a ticket can be very coarsely split into two main periods:

- the pre-ticket or **pre-event stage** during which tickets are elaborated, attendees are added, etc. and possibly requiring internal validations steps and/or external submissions to - and validations from - the competent authorities.
- the post-ticket or **post-event stage** during which attendee presence and billing statuses are entered, expenses are collected and the ticket is disclosed to relevant authorities.        

### Attendees

All types of tickets refer to a list of `attendees`, where an attendee is categorized (`category`) as either:

- a health care professional (`HEALTH_PROFESSIONAL` or `STUDENT`)
- a health care organization (`LEGAL_ENTITY`)
- a collaborator (`COLLABORATOR`), an individual belonging to the customer’s organization
- an influencer (`INFLUENCER`)
- an extra-regulatory non-LEA individual (`OTHER`) 

> Note that an attendee of a ticket is a specific version of that attendee, **only related to and belonging to that ticket**. The same attendee - logically identical - referred to in another ticket is an independent entity: modifying the attendee in one ticket will not update the attendee in the other.    

### Advantages

Attendees are associated to **packages** of **advantages** (an advantage - a.k.a. *benefit* - being for example a 40€ meal).
A ticket lists the packages that can be referred to by its attendees (packages and their advantages must hence be created in the ticket before an attendee can be associated to that package).     

Depending on the life-cycle stage a ticket is in, an attendee can be associated:   

- in the **pre-event stage**, to a ***single*** planned package (`planned_packages`) and its planned advantages (`planned_advantages`),
- during the **post-event stage**, to ***several*** actual packages  (`actual_packages`) and their actual advantages (`actual_advantages`).

![Tickets, Attendees and Advantages](images/tickets-attendees-advantages.jpg)

> Note that the same package can be assigned to several attendees belonging to the same ticket. The ***amount*** of each advantage listed by the package applies to each attendee (each attendee has a 40€ meal). However, if the package is `"is_distribution" : true`, the ***amount*** of each advantage is equally split among all the attendees assigned to that package (the two attendees of a distributed package with a 40€ meal advantage will each benefit of a 20€ meal).        


### Links Between Tickets

Tickets define links to other tickets (`ticket_links`). This typically occurs when speakers are contracted to speak during an event and a specific contract ticket is required. 

Contract tickets can either be one-shot, a contract established solely in the context of one specific event, or long-term (annual for example). In the latter case, several events can refer to that speaker and his or her annual contract each time he or she is solicited as a speaker.          

The following diagram illustrates the relations between tickets (including links to non-ticket entities for
a `SIMPLE_EVENT`) :

![Ticket Links](images/ticket-links.jpg)

- For their speakers, `EVENT` and `SIMPLE_EVENT` tickets can refer to one-shot or long-term `CONTRACT` tickets 
- Stand-alone `CONTRACT` tickets, `UNDECLARED_EVENT` tickets and `DONATION` tickets do not refer to any other tickets. 

Additionally `SIMPLE_EVENT` tickets refer to a non-ticket entity, their **simplified declaration** (`declarations`) which, in turn, refers to another non-ticket entity called **standardized agreement** (`conventions`) or *convention simplifiée* in French. 
These three entities and their relationships are detailed in a further section.  


### Links Between Attendees 

Speakers are always listed as attendees in the ***parent*** ticket (`EVENT` or `SIMPLE_EVENT`) and in their `CONTRACT` ticket as well. 

This is where not only are tickets linked together but so are speaker attendees: The speaker attendee of the `CONTRACT` ticket refers to its counterpart in the corresponding ***parent*** event ticket using the `attendee_link_id` attribute.   


![Contract Ticket Attendee to Event Ticket Attendee Link](images/attendee_link_id.jpg)

\newpage

## Tickets and Related Entities

The definition of NTU's central ticket entity (`tickets`) involves creating links to several other entities that define a ticket's behavior and determine its life-cycle.

![Ticket Related Entities](images/ticket-related-entities.jpg)


### Operations, Workflows and Validators

Beyond their basic types (`EVENT`, `SIMPLE_EVENT`, etc.), tickets in NTU are further qualified by the following two closely related elements: 

- A ticket ***operation*** (`operations`), a customer defined **sub-type** of a particular ticket's basic type (`event_type`)). 
- And a ***workflow*** (`workflows`), a customer defined process (termed *flux* in the French NTU UI) also associated to a particular ticket's basic type and that defines the required number of validation steps of a ticket in NTU.

A very simple example could be the need to represent impromptu meals that inherently require no validation steps in NTU. This would involve the following steps:

1. Defining an *"Impromptu Lunch"* ***operation*** associated to tickets of ***type*** `UNDECLARED_EVENT`,
2. And defining a *"No validation"* ***workflow*** also associated to tickets of ***type*** `UNDECLARED_EVENT` and for which no validation steps are required at all.

> Note that in the previous example, both the *"Impromptu Lunch"* ***operation*** and the *"No validation"* ***workflow*** have been associated to the same `UNDECLARED_EVENT` ***ticket type***. This *triplet* { **ticket type**, **operation**, **workflow** } must exist when creating a ticket, the API will reject the creation request otherwise.       

Operations, workflows and the type of ticket they are associated to are **customer defined** and configured by the customer via NTU's administration interface.    

An NTU validation workflow defines **at most two validation steps** (possibly none): `validator_1` and `validator_2`.
Validators are NTU users (`users`) that are expected to have the corresponding `roles` (`validator_1` and/or `validator_2`) for the tickets in which they are designated as a validator.

Ticket validators can evolve during a ticket's life-cycle (at least at the beginning of its life-cycle, as long as it has the `CREATING` status). When creating or updating an event, the API ensures that the specified number of validators is consistent with the ticket's workflow, that the validator users exist and have the required roles.    

### Ticket Initiator and Allocations

A ticket always specifies its **initiator** which is an NTU user (`users`) that must have the `initiator` role (`role`). Ticket initiators can evolve during a ticket's life-cycle (at least at the beginning of its life-cycle, as long as it has the `CREATING` status).

Users are also **customer defined** and configured by the customer via NTU's administration interface.   

The initiator of a ticket is the user that works on and manages that ticket throughout its life-cycle. For that user to actually see and have access to his or her tickets, ticket and user allocations (`allocations`) must be consistent with each-other. 

Allocations (`allocations`) - or what can be generically termed as sectorizations - are **customer defined** *sectors* specific to each customer's organization. NTU provides nine types of *sectors* that customers can use to sectorize their users and their tickets (in the previous diagram they have been represented as a whole (**[allocations]**)):

1.	`identities` (*entités*) 
2.	`therapeutic_areas` (*aires thérapeutiques*)
3.	`products` (*produits*)
4.	`regions` (*régions*)
5.	`sectors` (*secteurs*)
6.	`units` - in the sense of department - (*services*) 
7.	`networks` (*réseaux*)
8.	`ugas` (*Unités de Gestion Administrative*)
9.	`zones` (*zones*)

When creating or updating a ticket, and for all non-empty *sectors* defined by that ticket, its initiator must share at least one of the values of that sector. 

For example, if the ticket is assigned to an **'a'** and **'b'** `unit` and to a **'c'**, **'d'** and **'e'** `network` then a user assigned to the **'b'** `unit` and the **'e'** and **'f'** `networks` is accepted as an initiator. Whereas if that user were not assigned to the **'b'** `unit`, the creation or update of the ticket would be rejected by the API.          

| Entity | Unit | Network | ... | |
|--------|------|---------|-----|--|
| ticket | **'a'**, **'b'** | **'c'**, **'d'**, **'e'** | ... |  |
| user 1 | **'b'** | **'e'**, 'f' | ... | **Success** |
| user 2 | 'g' | **'e'**, 'f' | ... | **Failure** |


### CRM Users: Managers and Approvers

Other than defining in NTU who in their CRM (`responsibilities`) has approved (`APPROVER`) a ticket and who manages it (`MANAGER`), CRM users can also be used and referred to in agreement and contract documents.   

CRM Users are **customer defined** and configured by the customer via NTU's administration interface.   

> Note that a CRM user (`crm_users`) is not an NTU user (`users`) even if a CRM user could also be an NTU user. 

\newpage

## Ticket Life-Cycle 

The `ticket.status` and `ticket.workflow_step` attributes are the main attributes that define the life-cycle state of a ticket.
They are complemented by additional flags, `is_declared` and `is_archived`, described in the post-event section that follows.   

Understanding these attributes and flags clarifies the states of a ticket and when a ticket's state can be changed.   

### Pre-Event States 
<br>

| **`status`** | **`workflow_step`**   | **Description** |
|--------------|-----------------------|-----------------|
| `CREATING`   | ***null***            | ***En cours de création***: Initial state, ticket is at the very beginning of its life-cycle | 
| ***null***   | `FIRST_VALIDATION`    | ***Première validation***: Ticket pending first validation | 
| ***null***   | `SECOND_VALIDATION`   | ***Deuxième validation***: Ticket pending second validation | 
| `TO_EDIT`    | ***null***            | ***À modifier***: First or second validation rejected and ticket needs to be modified | 
| ***null***   | `CONTRACT_MANAGEMENT` | ***En cours de soumission & gestion***: Ticket has passed its validations steps (if any) and contracts are in the process of being created and sent to attendees. This ***includes*** the period of time during which ticket declaration or authorization to the relevant authorities is in progress | 
| ***null***   | `EVENT_IN_PROGRESS`   | ***Évènement en cours***: Basically a ticket that has completed all its pre-event stages can be moved to the ***in-progress*** state, including before its `start_at` date | 

###  Post-Event States
<br>

| **`status`** | **`workflow_step`**   | **Description** |
|--------------|-----------------------|-----------------|
| ***null***   | `EVENT_VALIDATING`    | ***Validation dépenses***: Ticket expense validation | 
| ***null***   | `EVENT_IS_FINISHED`   | ***Évènement terminé***: Ticket is finished, expenses related to attendee benefits are validated | 
| `CANCELED`   | **[*]**               | ***Évènement annulé***: Ticket can be canceled at any stage (pre or post event). It is final state, a canceled event cannot change state anymore. | 


**Additional post-event flags** 

| **flags**     | **Description** |
|---------------|-----------------|
| `is_declared` | Ticket is ready for disclosure/publication (***Prêt à la publication en Transparence Santé***) |
| `is_archived` | Ticket is archived and is not visible to NTU any more (***Bibliothèque***) |

### Changing a Ticket's Life-cycle State 

Other than understanding how to interpret the state of a ticket, using the set of state attributes described previously allow for changing the state of a ticket using the API's `lifecycle` endpoint.

**Moving a ticket forward in its life-cycle** is achieved using `"next_step": true`. This moves the ticket from the state it **is** in to the next logical state it **can be** in. For example, using `"next_step": true` on a ticket that is in `CONTRACT_MANAGEMENT` will move it to `EVENT_IN_PROGRESS`.

This guarantees that NTU's functional rules are applied for each state transition possibly rejecting the request because of business rules that are not met by the ticket. 

**Moving a ticket backward in its life-cycle** is achieved using `step` or `status`. For example, moving a ticket from the `CONTRACT_MANAGEMENT` back to `CREATING` is achieved using `"status": "CREATING"`.

> Keep in mind that the linked tickets of a particular ticket have their own separate and independent life-cycle: Changing the state of a ticket has no consequences whatsoever on its linked tickets.     

\newpage

## Standardized Agreements, Simplified Declarations and Simple Event Tickets 

The following section describes three levels of related entities where the highest level and corner-stone entity is a **standardized agreement** (`conventions`). 

![Simple Event Ticket Related Entities](images/simple-event-related-entities.jpg)

A **standardized agreement** is a **template** (or what could also be termed as an *agreement framework*) for a defined, recurring type of interaction with healthcare professionals - for example, certain meetings, training sessions, or professional contributions. 

Templates are established under an agreement between the relevant professional order and one or more representative industry organizations. They set out the conditions and information required for that particular interaction. They define for instance the expected average number of attendees as well as the limits of what the attendees can benefit from (`advantages` that are, strictly speaking, `planned_advantages`). 

The second level entities, and always referring to one of the templates, are simplified declarations or **déclarations simplifiées** (`declarations`). A simplified declaration is a streamlined way for a company to submit to the relevant authorities a convention that adheres to a specific **standardized agreement template**. 

Once a simplified declaration has been validated by the relevant instances, then simple event tickets (`SIMPLE_EVENT`) referring to that declaration can be organized and take place without requiring any further validation.   

*Standardized agreements* (`conventions`) are provided and maintained by NTU and reflect the current *standardized agreements* (templates) that can be used and referred to. They can be found in NTU's administration interface.

Simplified declarations (`declarations`) are created by the customer and, on creation, must refer to their *standardized agreement* (`conventions`). They can be found in NTU's administration interface.

Finally, once the simplified declaration has been submitted to the relevant instances and validated, it can be used and referred to by the simple event tickets (`SIMPLE_EVENT`) that fall within the scope of that simplified declaration. On creation, simple event tickets must specify the simplified declaration they refer to. 


### Advantages Inherited from Standardized Agreements  

As mentioned previously, a **standardized agreement** (`conventions`) acts as a **template** for both the simplified declarations and simple event tickets that refer to it, notably through a list of advantages (`advantages`) that simple event attendees can benefit from. 

When a simple event ticket is created it automatically inherits from a `planned_package` listing the advantages of the **standardized agreement template** (`planned_advantages`). This package can then be assigned to attendees although this is not mandatory, attendees can also be associated to customly created packages.


### Simplified Declaration Life-cycle  

Life-cycle states of a simplified declaration involve two internal validations, followed by their submission (`SENT`) to relevant authorities.
They can finally be `ACTIVATED` once validated by those authorities.      

| **`status`** | **`workflow_step`**   | **Description** |
|--------------|-----------------------|-----------------|
| `CREATING`   | ***null***            | Initial state, declaration is at the very beginning of its life-cycle | 
| ***null***   | `FIRST_VALIDATION`    | Declaration is pending first validation | 
| ***null***   | `SECOND_VALIDATION`   | Declaration is pending second validation | 
| `TO_EDIT`    | ***null***            | First or second validation rejected and declaration requires modification | 
| ***null***   | `SENT`                | Declaration has been submitted to the relevant instances and is pending validation | 
| ***null***   | `ACTIVATED`           | Declaration is validated and can be used by simple event tickets | 

> Note that simplified declarations, contrarily to tickets have no equivalent `lifecycle` endpoint. 

## Contacts

Contacts (`contacts`) share the same set of attributes as attendees (`attendees`), follow the same rules and are categorized exactly in the same way but **are not associated to any ticket**.

When creating or modifying a ticket (`tickets`), the user can search for a contact and add it as an attendee of that ticket. 
In doing so, NTU creates a copy (a clone) of that contact meaning that modifying one will have no effect on the other: the original contact and its copy as a ticket attendee are two completely separate entities.

Conversely, NTU provides the way to save a ticket attendee as a contact so that the saved contact can be later used in other tickets. The same rules apply as previously: The new contact is a clone of the attendee and both are completely separate entities.      


## Documents

### Ticket Related Documents

Ticket `attachments` represent any number of general-purpose documents that can be attached to a ticket during the whole of its life-cycle.
These documents are categorized (`type`) and a typical example is the `EVENT_PROGRAM` document describing an event's program.       

The `expense_reports` and `signing_sheets` represent specific types of documents that are added at the **post-event** stage of a ticket.

> Note that `signing_sheets` refers to a unique document. The signing sheet can be replaced by another version of it but a ticket is only ever associated to at most one signing sheet during its lifecycle.     


### Attendee Related Documents

Attendee `document_attendees` represent any number of general-purpose documents that can be attached to an attendee during the life-cycle of its ticket.
These documents are categorized (`type`) and a typical example is the `SIGNED_CONTRACT` document describing the signed version of the attendees contract or agreement.       

## NTU's Cross-system Identifiers

Cross-system identifiers are required to identify entities across a customer's information systems (customer CRM, SAP Concur, etc.). 

NTU provides ***placeholder attributes*** (such as the `tickets.external_code` attribute) supplying customers with the means of identifying entities in NTU that have a counterpart in one of their information systems. 

On the conditions that the placeholder attribute of an entity is correctly assigned when that entity is created in NTU, is ***stable over time***, and consistently used throughout all the customer's data-sources, using those placeholder attributes perfectly meets the cross-system identifier requirement.

NTU's cross-system placeholder attributes are the following:

- Tickets: `tickets.external_code`
- Attendees: `attendees.external_id`
- Contacts: `contacts.external_id`
- Declarations: `declarations.external_code` 
- Users: `users.staff_id`, and potentially `users.email` 
- CRM Users: `crm_users.staff_id`, and potentially `crm_users.email`

## API FAQ

### What is the general usage pattern to navigate through NTU's API entities? 

The general usage pattern to navigate entities is based on the distinction between endpoints that **list entities** (`GET /[entity]/`) and those that **retrieve a unique entity** (`GET /[entity]/[identity]`).

**Entity-listing end-points**, that often come with parameters providing the means to filter entities based on specific criteria, return a list of entities only containing what can be termed as **identity attributes** and that can be then used to retrieve the whole definition of one of the listed entities.

For example, invoking the `GET /tickets/` end-point with criteria specified on the `event_type` and `status` of the ticket will return a payload that looks like what follows:   

```json
{
    "status": "success",
    "data": [
        {
            "id": "884858bd-affe-4bf1-b7fc-f14587b79e69",
            "code": "UTO-CO-AU-318-29082026",
            "external_code": "TEST-Evt-015",
            "name": "Name of TEST-Evt-015"
        },
        {
            "id": "c18ede7c-05fb-473b-b472-4ac2475e8233",
            "code": "UTO-CO-AU-129-06082026",
            "external_code": "TEST-Evt-016",
            "name": "Name of TEST-Evt-016"
        }
    ],
    "pagination": {
        "total": 2,
        "limit": 20,
        "current_page": 1,
        "last_page": 1,
        "from": 1,
        "to": 2,
        "count": 2
    }
}
```

**Unique-entity-retrieval end-points** specify the identity of the entity in the endpoint's URL and receive a response containing the complete definition of that entity.

Using the result of our previous example, invoking 

- `GET /tickets/884858bd-affe-4bf1-b7fc-f14587b79e69` 
- or `GET /tickets/UTO-CO-AU-318-29082026` 

will both return:

```json
{
    "status": "success",
    "data": {
        "id": "884858bd-affe-4bf1-b7fc-f14587b79e69",
        "code": "UTO-CO-AU-318-29082026",
        "external_code": "TEST-Evt-015",
        "name": "Name of TEST-Evt-015",
        "description": "Evt description",
        "place": "Venue of event",
        "event_type": "CONTRACT",
        "status": "CANCELED",
        "event_specialty": "NEPHROLOGY",
        ...,
    }
}
```

### How are attendee health specialties managed? 

A health-care professional (`HEALTH_PROFESSIONAL` or `STUDENT`) attendee (`attendees`) has a list of `specialties`.

Each version of NTU deployed for a new customer comes with a predefined list of official `specialties` that a customer cannot modify (`"is_editable": false`). However, using NTU's administration interface, a customer can add specific specialties to which attendees can refer to. 

The API provides end-points to read those specialties but none to provision or modify them through the API. 
