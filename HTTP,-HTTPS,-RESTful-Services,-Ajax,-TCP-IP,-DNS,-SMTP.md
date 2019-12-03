## HTTP and HTTPS

Hyper Text Transfer Protocol Secure (HTTPS) is the secure version of HTTP, the protocol over which data is sent between your browser and the website that you are connected to. The 'S' at the end of HTTPS stands for 'Secure'. It means all communications between your browser and the website are encrypted. HTTP defines methods to indicate the desired action to be performed on the identified resource.

**HTTP Request Methods:**

* GET - Retrieve / load a resource
* POST - Create / store a resource
* PUT - Update a resource
* DELETE - Delete (remove) a resource
* PATCH - Update resource partially
* HEAD - Retrieve the resource's headers

## Rest and RESTful Services

Representational state transfer (REST) is a style of software architecture. As described in a dissertation by Roy Fielding, REST is an "architectural style" that basically exploits the existing technology and protocols of the Web.

RESTful is typically used to refer to web services implementing such an architecture. Provides access to server-side resources via HTTP and REST.
```
Create a new post
POST http://some-service.org/api/posts
Get all posts / specific post
GET http://some-service.org/api/posts
GET http://some-service.org/api/posts/17
Delete existing post
DELETE http://some-service.org/api/posts/17
Replace / modify existing post
PUT / PATCH http://some-service.org/api/posts/17
```

## Difference between REST and AJAX

* AJAX basically refers to making asynchronous request in JavaScript, traditionally sending/receiving XML (although nowadays, JSON is often used instead of XML). So that's the technique you use on client-side.

```
Note: 
1. AJAX == Asynchronous JavaScript And XML
1.1. Technique for background loading of dynamic content / data
1.2. Web pages / apps load data from the Web server and render it

2. Two types of AJAX
2.1. Partial page rendering
- Load HTML fragment + show it in a <div>
2.2. JSON service
- Load JSON object and display it with JavaScript / jQuery
```

* REST is a concept for HTTP request exchange, so you're making RESTful request calls (e.g. 'get') against the REST-API you implemented on server side.

They’re not alternatives. They’re overlapping concepts.

AJAX may stand for Asynchronous JavaScript and XML, but it really just refers to using any kind of asynchronous HTTP call from a web front-end to a server back-end. Similarly, XHR/XmlHttpRequest() is used for AJAX calls, but there’s no requirement to use XML as the serialization format. In fact, most of the data transferred by XHR is JSON these days because XML is bulky and hard to read.

REST is a paradigm for designing web services. Namely, it:

* is built on HTTP and makes use of existing HTTP verbs (GET/POST/PUT/DELETE/etc.)
* uses a logical/intuitive URL structure to represent different API endpoints named after business objects
* is not stateful (all state information is kept client-side, and all information needed by the web service to fulfill a request is encapsulated in the request itself)

I.e. `GET /users` and `DELETE /users/bob` should do exactly what they sound like (retrieve a list of users and delete the user “bob”). A true RESTful API won’t make me do something like `POST /delete_customer` with the customer ID specified in the form data or as part of the session data.

There are a lot of other nuances (Representational state transfer), but this is the gist of what people generally mean when they say RESTful.

So most modern AJAX calls are to RESTful APIs using JSON serialization. But REST APIs are also used by non-web-applications (e.g. mobile or desktop applications). Outside of the context of a web client, it’s not really referred to as AJAX, since the “asynchronous” part of AJAX is primarily to distinguish AJAX requests from page loads or form submissions that cause a page refresh.

Finally, when you submit a question or answer to Quora, it’s AJAX but not a REST call. The main endpoint used seems to be /webnode2. That’s clearly not a very RESTful API design. Additionally, it looks to be a JSON-based RPC protocol.

### Workflow: web server <-> web client

1. HTTP request (initial page load)
2. HTTP response (HTML page)
3. UI Interaction
4. AJAX request
5. AJAX response (asynchronous) and Returns data as JSON to AJAX handler
6. AJAX handler modify the page DOM
7. Steps 3-6 repeats unlimited times.

## The XMLHttpRequest Object

All modern browsers have a built-in XMLHttpRequest object to request data from a server. The XMLHttpRequest object can be used to request data from a web server.

The XMLHttpRequest object is a developers dream, because you can:

* Update a web page without reloading the page
* Request data from a server - after the page has loaded
* Receive data from a server  - after the page has loaded
* Send data to a server - in the background

**1. HTTP GET**
```
function httpGet(theUrl)
{
    var xmlHttp = new XMLHttpRequest();
    xmlHttp.open( "GET", theUrl, false ); // false for synchronous request
    xmlHttp.send( null );
    return xmlHttp.responseText;
}
```
```
function httpGetAsync(theUrl, callback)
{
    var xmlHttp = new XMLHttpRequest();
    xmlHttp.onreadystatechange = function() { 
        if (xmlHttp.readyState == 4 && xmlHttp.status == 200)
            callback(xmlHttp.responseText);
    }
    xmlHttp.open("GET", theUrl, true); // true for asynchronous 
    xmlHttp.send(null);
}
```
```
$.get(
    "somepage.php",
    {paramOne : 1, paramX : 'abc'},
    function(data) {
       alert('page content: ' + data);
    }
);
```

**2. HTTP POST**

```
var http = new XMLHttpRequest();
var url = "get_data.php";
var params = "lorem=ipsum&name=binny";
http.open("POST", url, true);

//Send the proper header information along with the request
http.setRequestHeader("Content-type", "application/x-www-form-urlencoded");

http.onreadystatechange = function() {//Call a function when the state changes.
    if(http.readyState == 4 && http.status == 200) {
        alert(http.responseText);
    }
}
http.send(params);
```
```
$.post( "ajax/test.html", function( data ) {
  $( ".result" ).html( data );
});
```
```
$.ajax({
  type: "POST",
  url: url,
  data: data,
  success: success,
  dataType: dataType
});
```
## TCP/IP

Short for transmission control protocol/Internet protocol, **TCP/IP** is a set of rules (protocols) governing communications among all computers on the Internet. More specifically, **TCP/IP** dictates how information should be packaged (turned into bundles of information called packets), sent, and received, as well as how to get to its destination.

### How does TCP/IP work?

As the name implies, **TCP/IP** is a combination of two separate protocols: **TCP** (transmission control protocol) and **IP** (Internet protocol). The Internet Protocol standard dictates the logistics of packets sent out over networks; it tells packets where to go and how to get there. IP allows any computer on the Internet to forward a packet to another computer that's one or more intervals closer to the packet's recipient. You can think of it like workers in a line passing boulders from a quarry to a mining cart.

The Transmission Control Protocol is responsible for ensuring the reliable transmission of data across Internet-connected networks. **TCP** checks packets for errors and submits requests for re-transmissions if any are found.

### Three of the most common TCP/IP protocols

* **HTTP** - Used between a web client and a web server, for non-secure data transmissions. A web client (i.e., Internet browser on a computer) sends a request to a web server to view a web page. The web server receives that request and sends the web page information back to the web client.
* **HTTPS** - Used between a web client and a web server, for secure data transmissions. Often used for sending credit card transaction data or private data from a web client (i.e., Internet browser on a computer) to a web server.
* **FTP** - Used between two or more computers. One computer sends data to or receives data from another computer directly.

### Domain names and TCP/IP addresses

The **TCP/IP** address for a website or web server is not easy to remember. To remedy this issue, a domain name is used instead. For example, **216.58.216.164** is one of the IP address for Google and **google.com** is the domain name. Using this method, instead of a set of numbers, makes it much easier for users to remember Computer Hope's web address.

### What are the different layers of TCP/IP?

There are four total layers of **TCP/IP** protocol, listed below with a brief description.

* **Network Access Layer** - This layer is concerned with building packets.
* **Internet Layer** - This layer uses IP (Internet Protocol) to describe how packets are to be delivered.
* **Transport Layer** - This layer utilizes UDP (User Datagram Protocol) and TCP (Transmission Control Protocol) to ensure the proper transmission of data.
* **Application Layer** - This layer deals with application network processes. These processes include FTP (File Transfer Protocol), HTTP (Hypertext Transfer Protocol), and SMTP (Simple Mail Transfer Protocol).

## DNS - Domain Name System

The **Domain Name System** (**DNS**) is the phonebook of the Internet. Humans access information online through domain names, like nytimes.com or espn.com. Web browsers interact through Internet Protocol (IP) addresses. **DNS** translates domain names to IP addresses so browsers can load Internet resources.

Each device connected to the Internet has a unique **IP** address which other machines use to find the device. **DNS** servers eliminate the need for humans to memorize IP addresses such as 192.168.1.1 (in IPv4), or more complex newer alphanumeric IP addresses such as 2400:cb00:2048:1::c629:d7a2 (in IPv6).

## SMTP - Simple Mail Transfer Protocol

Short for Simple Mail Transfer Protocol, **SMTP** is an Internet standard for the sending of e-mail messages over port 25. While it is mostly used for transfer from one mail server to another, some client mail applications use **SMTP** for relaying messages; whereas receiving happens via **POP** or **IMAP**.
