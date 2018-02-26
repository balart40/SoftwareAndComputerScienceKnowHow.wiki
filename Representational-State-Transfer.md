# Welcome to the REST wiki!



* **Table Of Contents**
    * [What does REST stands for?](#what-does-rest-stands-for)
    * [RESTful Systems](#restful-systems)
    * [Links](#links)

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />

##  what does rest stands for
* REST stands for REpresentational State Transfer

<br />

## origins of rest
* Described by [Roy Fielding](https://en.wikipedia.org/wiki/Roy_Fielding) in his doctoral dissertation (see [links](#links) section)


## restful systems
* Except for the requirement that REST is based on HTTP, a system that conforms the following principals is said to be "RESTful"
    * All component of the system communicate through interfaces with defined methods and dynamic code
    * Each component is uniquely identified through a hypermedia link (URL)
    * A client/server architecture is followed
    * All communication is stateless
    * Architecture is tiered, and data can be cached at any layer
* The formal REST architectural contraints are as follows
    * **client-server architecture**
         * Separate the UI concerns from data storage concerns
    * **Statelessness**
         * That is, each request contains all of the information necessary for a connector to understand the request.
         * Interactions can be processed in parallel
    * **Cacheability**
         * Client/Server responses must define themselves as cacheable
         * A cache may be used by a client to avoid repetition of network communication
         * A cache may be used by a server to avoid repeating the process of generating a response
    * **Layered system**
         * Allow intermediaries like proxies, gateways, and firewalls to be introduced at various points in the communication without changing the interfaces between components
         * With the aforementioned a client cannot ordinarily tell whether it is connected directly to the end server or an intermediary along the way.
    * **Code on demand (optional )**
         * Allows client functionality to be extended by downloading and executing code in the form of applets or scripts transferred by the server
    * **Uniform Interface**
         * Distinguishes REST architectural style from other network-based styles
         * Implementations are decoupled from the services they provide
         * 4 Interface constraints
             * Identification of resources
             * Manipulation of resources through representations
             * self-descriptive messages
             * hypermedia as the engine of application state
* We can try to map the aforementioned principals with the REST architectural constraints previously seen

| Principals                             | [Architectural Constraint](#links)      | 
| -------------------------------------- | ---------------------------------------:| 
| All component |  Code on Demand               | 
| NA            |  NA                           | 
| NA            |  NA                           | 
| NA            |  NA                           | 
| NA            |  NA                           | 

## links
* Roy Fielding doctoral dissertation of REST "Architectural Styles and the Design of Network-based Software Architectures"
    * https://www.ics.uci.edu/%7Efielding/pubs/dissertation/top.htm    
* REST Architectural Constraints
    * https://en.wikipedia.org/wiki/Representational_state_transfer#Architectural_constraints