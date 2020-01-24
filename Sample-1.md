# Working with Web Services
When you create a web application, you can access data from a web service in addition to hosting your application on a web service. For example, you may want to use a database or access external files from your application. The web service hosting your web application sends requests to the web service you’re trying to access, and that web service sends responses back. The web service you're trying to access is also known as the target web service.

While you’re developing the application, you need to know the origin of the web service hosting your web application as well as the origin of the target web service.
<!-- first draft of section complete -->

## Parts of a server origin
For example, a web application hosted at http://localhost:8080/Demo/MyExample.html has the origin http://localhost:8080. A server origin contains three parts:

![Visual defining a server origin's three parts; described in the following table.](https://github.com/hm631/writing-samples/blob/master/origin.png)

| Part | Definition | Example|
| --- | --- | --- |
| Scheme | Protocol the web service uses. | http://, https://, ftp:// |
| Host | Domain name or IP address of the service. | localhost, github.com, 216.3. 128.12 |
| Port | TCP port of the web service. If you don't specify a port, the web service uses the default port. | :8080, :80, :81 |

> **Note**
> The server origin does not include the path after the port.

## Types of origin requests
Once you know the origin of the host web service and the target web service, determine whether requests from the web application to the target web service will be same-origin requests or cross-origin requests. If both origins are identical, requests from the web application to the web service are same-origin requests. If there is any difference between the two origins, requests from the web application to the web service are cross-origin requests.

Browsers running web applications do not impose restrictions on same-origin requests. Web applications that perform cross-origin requests are subject to the _Cross-Origin Resource Sharing_ (CORS) mechanism. By default, a web browser blocks all cross-origin requests made to a target web service that is not configured to support CORS.

> **Note**
> WebVIs that execute in the development environment are hosted using an embedded web service with an origin of http://localhost:_<port>_. The port is assigned by your operating system based on availability and varies between instances of the development environment. Other web services do not share the origin of a WebVI executing in the development environment. Any HTTP request made by a WebVI executing in the development environment that does not target a user resource is considered a cross-origin request and is subject to the CORS mechanism.
<!-- edit to make this a bit easier to understand -->

## Cross-Origin HTTP Requests
Cross-origin HTTP requests, either simple or non-simple, determine whether the browser asks the target web service before sending a request.

### Simple requests
_Simple requests_ are cross-origin HTTP requests that do not require prior approval from the target web service before the request can be sent by the browser. An HTTP request must meet the following criteria to execute as a simple request:
* Use a GET, HEAD, or POST node to make the request.
* Include only [CORS-safelisted request-headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#Simple_requests) in the request.
* Set the Content-Type request header to one of the following values:
  * `application/x-www-form-urlencoded`
  * `multipart/form-data`
  * `text/plain`
<!-- add example of simple request -->

### Non-simple requests
_Non-simple requests_ are cross-origin HTTP requests that must get approval from the target web service to send the actual HTTP request. The web browser sends a CORS _preflight request_ to the target web service to ask for approval. The response to the CORS preflight request determines if the web browser can proceed to send the actual HTTP request. A cross-origin HTTP request executes as a non-simple request if it violates any of the criteria for a simple request.
<!-- add example -->

### Credentialed requests
CORS also enables _credentialed requests_. Credentialed requests may use HTTP cookies and HTTP Authentication headers, or allow TLS client certificates. By default, browsers do not include credentials with a cross-origin HTTP request. However, you can use the Configure CORS node in a WebVI to include credentials with a cross-origin request. The Configure CORS node has no effect on same-origin HTTP requests.
<!-- add example -->

## Enabling CORS for a Web Service
To incorporate resources from a different origin into your web application, configure CORS for the server hosting those resources. <!-- fix this intro to use similar terms as other sections and to tell users what they need to know before starting -->

1. Refer to the web service documentation or contact the web service administrator to verify if the web service allows cross-origin requests using CORS.
> **Note**
> The target web service must enable cross-origin requests to allow HTTP requests from a WebVI executing in the development environment.
2. Determine whether the web service requires credentialed CORS requests. If the web service requires credentialed requests, refer to _Sending a Credentialed Cross-Origin HTTP Request_ to configure your application to send credentialed requests.
3. Ensure the web service administrator includes an `Access-Control-Allow-Origin` header in HTTP responses to enable cross-origin HTTP requests to the web service.
    * For non-credentialed simple CORS requests, set the `Access-Control-Allow-Origin` header to one of the following values:
      * The wildcard value (*) that allows any origin to access a resource. NI recommends using this value only during the development of your application.
      * The origin of the web application performing the HTTP request.
    * For credentialed simple requests, ensure the web service includes the following header values in responses to the web application:
      * `Access-Control-Allow-Origin` header set to the origin of the web application performing the HTTP request.
      * `Access-Control-Allow-Credentials` header set to True.

Refer to the [Mozilla Developer Network documentation on HTTP access control](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) for additional information on advanced CORS configurations, including:
* Responding to a CORS preflight request during a non-simple CORS request
* Handling headers for browser caches
* Accepting additional request headers from a browser
* Allowing the browser to have access to additional response headers
<!-- try to figure out how to better include the advanced CORS configuration info -->