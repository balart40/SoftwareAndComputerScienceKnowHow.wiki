# Welcome to the REST wiki!



* **Table Of Contents**
    * [What does REST stands for?](#what-does-rest-stands-for)
    * [RESTful Systems](#restful-systems)
    * [What is REST](#what-is-rest)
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
         * **4 Interface constraints**
             * **Identification of resources**
                 * Any information that can be named can be a resource: a document or image, a temporal service.
                 * REST uses a resource identifier to identify the particular resource involved in an interaction between components.
                 * Individual resources are identified in requests, for example using URIs in Web-based REST systems.
                 * The server may send data from its database as HTML, XML or JSON, none of which are the server's internal representation.
             * **Manipulation of resources through representations**
                 * When a client holds a representation of a resource, including any metadata attached, it has enough information to modify or delete the resource
             * **self-descriptive messages**
                 * Each message includes enough information to describe how to process the message.
             * **hypermedia as the engine of application state**
                 * [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS)
                 * Having accessed an initial URI for the REST application a REST client should then be able to use server-provided links dynamically to discover all the available actions and resources it needs

## what-is-rest
* Can be described as technology and platform-independent architecture, where loosely coupled components communicate via interfaces over standard web protocols.
* Differs form other SW architectures in that it marries concepts of SW architecture (interfaces, components, connectors, patterns, etc.) with those of Network Architecture (portability, BW, throughput, protocol latencies, etc.).
* This makes REST ideal for distributed software systems.
* With REST you use the same mechanism used to request a web page (HTTP query URL), for example the request for an employee's benefits information from a HR web service
```
http://humanresources.com/benefits?user=<USER_SSID>&type=full_time_employee.
```
* The aforementioned query could be parsed by a web application with a Java Servlet
* The Java Servelt doPost would return a human readable text
```java
protected void doPost( HttpServletRequest req, HttpServletResponse resp)
  throws ServletException, IOException
{
    ServletOutputStream out = resp.getOutputStream();
    String response;
 
    String userSSID = req.getParameter("user");
    String userType = req.getParameter("type");
    if ( userType.equals("full_time_employee")) {
        Employee emp = lookupUser(userSSID);
        String medPlan = emp.getMedicalPlan();
        String dntPlan = emp.getDentalPlan();
        String retPlan = emp.getRetirementPlan();
        Response = "User " + emp.getFullName() +
                   " has medical plan: " + medPlan +
                   ", and dental plan: " + dntPlan +
                   ", and retirement plan: " + retPlan;
    }
    else {
        // ...
    }
    // Output the response from the worker
    out.println(response);
}
```


## links
* **Roy Fielding doctoral dissertation of REST "Architectural Styles and the Design of Network-based Software Architectures"**
    * https://www.ics.uci.edu/%7Efielding/pubs/dissertation/top.htm    
* **REST Architectural Constraints**
    * https://en.wikipedia.org/wiki/Representational_state_transfer#Architectural_constraints
* **SOA, Web Services and RESTful Systems**
    * http://www.drdobbs.com/web-development/soa-web-services-and-restful-systems/199902676?pgno=2