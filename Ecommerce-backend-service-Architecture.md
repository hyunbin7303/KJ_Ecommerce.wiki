This document explains how KJ Ecommerce backend service built with following the architecture of DDD.
DDD stands for Domain - Driven Design and this is used in various enterprise application to... ~~

Domain - This is a project where it defines logic concepts, principles and acts of data such as domain validation and expressions.
Here is the concepts we can think of:
* Entities : POCO classes, construction, and model validation.
* Aggregate : The rules, computation, logic of domains, and related objects when updating the domain. According to Martin Fowler, an aggregate is a cluster of domain objects that can be treated as a single unit.
* Value objects: The value of an object related to Domain entities. In principle, ValueObjects have no identity, and once been initialized, will not be modified. They can be understood as immutable classes.
* Interfaces: They help define business behaviors, etc. Other layers will be responsible for implementing these definitions.
* Repository Interfaces/ServiceBase: The Interfaces of generic repositories, domain repositories, and services. Other layers will inherit and develop them.
ILogger/DTOs/Exceptions: Notifications and information are transferred to other services.


Application
Application layer is where








Reference : https://enlabsoftware.com/development/domain-driven-design-in-asp-net-core-applications.html