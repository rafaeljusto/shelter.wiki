This section describes the project design, that was created with the objectivity to have great performance and easy-to-use interface. The main idea of this project is to make it easy for a registry or a provider to control your client's DNS servers, helping them to configure them correctly.

![Scan Diagram](http://dnsshelter.s3-website-sa-east-1.amazonaws.com/img/shelter-modules.png)

The system was designed with modules that can independently be turned off or on, allowing you to have different instances of the shelter system, each one with a different row. This could bring the redundancy and scalability that you need. If you have a many servers and load balancers, one possible idea of architecture could be:

![Scan Diagram](http://dnsshelter.s3-website-sa-east-1.amazonaws.com/img/shelter-architecture.png)

In the following sections we are going to describe each module.

## Table Of Contents
- [Scan](#scan)
- [REST](#rest)
- [Notification](#notification)
- [Web Client](#web-client)

## Scan

The core of this project is the domain scan system, that is responsible for checking the DNS and DNSSEC configuration of each domain registered in the Shelter's database. Each time that the scan job is started, an algorithm select the domains to be checked, giving priority for the domains that already had problems in the last check.

![Scan Diagram](http://dnsshelter.s3-website-sa-east-1.amazonaws.com/img/scan-diagram.png)

The scan system was decomposed in different components to have one component for each I/O operation type. Each component runs in an different go routine and can work concurrently. The data shared between the go routine (that are domain objects) is passed using channels in a producer/consumer schema, so we don't need to lock any structure. All channels have buffers, so each part can queue many domains before it gets blocked waiting for the other component to consume the data.

**Alert:** Do not use this module behind a [stateful firewall](http://en.wikipedia.org/wiki/Stateful_firewall) because it does a lot of DNS queries.

### Injector

Responsable for retrieving the data from the database, it uses the strategy of retrieving the domain as soon as it is selected by the database. The main objectivity for creating this component is avoid loosing time during the database I/O. The following rules are going to be applied to each domain to decide if it is going to be checked or not:

* The longer the last check occurred, better are the chances to select the domain for the scan
* Signatures near X days from the expiration date

When the injector finish loading domains, it sends a signal for the querier dispatcher that it can stop working.

### Querier Dispatcher

The dispatcher querier component receive the domains from the injector and send to each pre-created querier in a round robin schema. The dispatcher is also responsible for waiting for all queriers to finish and send the signal for the collector that there's no more data.

### Querier

Querier will retrieve each domain sent by the dispatcher and will perform a network DNS query. For domains with DS records it will also do another DNS query to retrieve the DNSSEC keys. If the system detects that the host that we are sending the request is receiving to many requests per second from our system, the request is postponed. Also, when we receive timeout answer from a authoritative nameserver, we retry the request a number of times before really setting the nameserver status as not responding.

The response of each query will pass into nameserver and DS policies that are going to decide the status of each nameserver and DS record. Bellow you will find all the policies that are going to be applied:

* Check if the response was successful
* Check if the server has authority for the domain
* Check if there's a CNAME in the APEX
* Check SOA version between nameservers
* Check if there's a DNSKEY that matches the DS record
* Check if DNSKEY is the secure entry point
* Check if there's a signature for the DNSKEY
* Check if the DNSKEY's signature validates
* Check if the DNSKEY's signature is expired
* Check if DNSKEY hash is equal to the DS record

After the new state is applied the domain object is sent to the collector component. The querier dispatcher component is the responsible for signalizing for the queriers components that we are finished.

### Collector

The objectivity of the collector component is to store a specific number of domains sent by the querier component, and than save all then at once in the database. With that we minimize the database I/O.

## REST

To manage (create, update, retrieve, delete) the objects that are going to be scanned we created a HTTP REST interface. We choose this interface because HTTP is a known protocol and make it easier to integrate with current registries systems. Bellow we will describe each part of the REST server.

![REST Diagram](http://dnsshelter.s3-website-sa-east-1.amazonaws.com/img/rest-diagram.png)

The components were designed in a way to make it easy for maintenance and testing.

### Server

This component is responsible for listening the sockets, and loading the [ACL](http://en.wikipedia.org/wiki/Access_control_list) and messages configuration file. It launches the Mux component to deal with each request received via sockets.

### Mux

The Mux component is the first step when a new request arrives. It is the responsible for many initial checks that are listed bellow.

* Remote address is in ACL
* There's a handler to handle the given URI
* Checking HTTP headers
  * Accept-Language, if exists, has only supported values
  * Accept, if exists, has only supported values
  * Accept-Charset, if exists, has only supported values
  * Content-Type, if exists, has a supported value
  * Content-MD5, if exists, corresponds to the content MD5 hash
  * Date, if exists, has a valid format and is inside the time frame
  * Authorization has a valid content, this implies on the existence of the HTTP Date header field

Beyond the HTTP header checks the Mux will also start the database connection, create the request context (we will explain later in the Context section) and finally call the handler to deal with the specific request.

After the handler has finish its job, the Mux will use the information stored in the context to build the response to the client. It will also set the following HTTP headers in every response: Content-Type, Content-Length, Content-Language, Content-MD5 (if there's a content), Accept, Accept-Language, Accept-Charset, Accept-Encoding and Date. In case of a HEAD method Mux will ignore the content stored in the context.

### Handler

This component is responsible for doing all the action. Depending on the HTTP method it will perform different approaches over the objects. It will also look for conditional HTTP headers: If-Modified-Since, If-Unmodified-Since, If-Match and If-None-Match. Not all of the handlers support this conditional HTTP headers, check the [REST API](https://github.com/rafaeljusto/shelter/wiki/REST-API) for more information. 

All information consumed and generated by a handler is retrieved or saved in the context. This is necessary to create only one point that generates the response message, this makes it easy for maintenance. Finally, a handler can also return some extra HTTP headers that the mux component doesn't add, such as ETag, Last-Modified and Location.

### Context

All information related to a request is stored in the context component during the request live, such as database connection, system possible messages, request content, response HTTP status code, response content and extra HTTP headers that a handler could use for sending back to the client something that the mux component don't care about.

The context component offers many methods to make it easy for the programmer to answer JSON messages or to stop immediately on an error.

## Notification

The main objective of this system is help clients to configure correctly the DNS for their domains. For that reason the system periodically alert all domains that had configuration problems detected by the scans. The alert is going to be by e-mail to the owners associated with the domain. The system has multi-language support, so is possible to define a specific language for each owner.

The Shelter system has an error tolerance before alerting the owners about the domain problems, this is necessary to avoid temporary errors that can only confound the domain's owners. The error tolerance algorithm is configurable, as shown bellow.

* Alert nameserver's timeout after X days that the timeout continue occurring
* Alert nameserver's error after X days that the error continue occurring
* Alert DS' timeout after X days that the timeout continue occurring
* Alert DS' error after X days that the error continue occurring
* Alert DNSSEC's signature (RRSIG) is near expiration before X days of the expiration

The e-mail templates sent to the owners are also configurable using a Go language specific template format to allow an easy way to show the necessary information, more details will be described in the [configuration section](https://github.com/rafaeljusto/shelter/wiki/Install-and-configure).

## Web Client

To make it easier for a small registry or provider to manage the domains, a built-in web client interface was developed. This client is nothing more than a proxy to the REST server using [HTML5](http://www.w3.org/TR/html5/) and [AngularJS](http://angularjs.org/). As we are using new features from HTML5, only the last versions of the browsers are going to be compatible with the interface.

The web interface has only the basic actions to manage domains in the Shelter system, if the user wants a more sophisticate approach, he should send commands directly to the REST interface.