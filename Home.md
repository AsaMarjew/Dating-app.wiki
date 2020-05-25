Welcome to my Block-tech wiki!

# Back-end Development
## Week 1
### [Introduction to Node.js](https://nodejs.dev/introduction-to-nodejs)
Node.js is open-source, cross-platform, and runs on JavaScript. It allows handling thousands of concurrent connections with a single server without creating a thread for every request. (“Introduction to Node.js,” n.d.)

### [Differences between Node.js and the Browser](https://nodejs.dev/differences-between-nodejs-and-the-browser)
JavaScript is used both in the browser and in Node.js, but building a Node.js application is a completely different thing than building apps that run in the browser. A huge advantage for a front-end developer is that the same program language is used for front-end as well as back-end. 
The difference:
* In the browser your interact most of the time with the DOM of APIs (Cookies). In Node.js they don't exist, you don't have the ```document```, ```window```, and other objects.
* Node.js provides nice APIs who aren't available in the browser.
* In Node.js you control the environment, you know which version of Node.js you run in the application (except for open-source application that can deploy anywhere). In the browser environment you don't know which browser your visitors will use. This means that you need to use older versions op JavaScript/ ECMAScript.
* Node.js uses the CommonJS module system, in the browser the ES Modules standard is being implemented.
(“Differences between Node.js and the Browser,” n.d.)

### [The V8 JavaScript Engine](https://nodejs.dev/the-v8-javascript-engine)
Google Chrome is powered by the JavaScript engine V8. The engine is independent of the browser in which it's hosted.  
Other browsers have their own JavaScript engine:
* Firefox has SpiderMonkey
* Safari has JavaScriptCore (also called Nitro)
* Edge has Chakra
* and many others exist as well.  
V8 is written in C++ and runs on MAC, Windows, Linux, and several other systems. The implementation details of V8 you can find on [V8 official site](https://v8.dev/).  
JavaScript is considered an interpreted language, but now JavaScript engines no langer just interpret JavaScript, they compile it.
(“The V8 JavaScript Engine,” n.d.)

### [The Fundamentals - Server Side](https://syntax.fm/show/188/the-fundamentals-server-side)


### [The JavaScript engine visualized](https://dev.to/lydiahallie/javascript-visualized-the-javascript-engine-4cdf)


### What is Boilerplate?
Boilerplate is the term used to describe sections of code that can be included in many places with little or no alteration. Boilerplate code is a piece of code that can be used over and over again or we can say it, a piece of reusable code. (Ardian, 2019)

### FreeCodeCamp - Managing Packages with Npm
The Node Package Manager (npm) is a command-line tool used by developers to share and control modules (or packages) of JavaScript code written for use with Node.js.  
When starting a new project, npm generates a package.json file. This file lists the package dependencies for your project. Since npm packages are regularly updated, the package.json file allows you to set specific version numbers for each dependency. This ensures that updates to a package don't break your project.  
The package.json file is the center of any Node.js project or npm package. It stores information about your project, similar to how the <head> section of an HTML document describes the content of a webpage. 
(“FreeCodeCamp.org,” n.d.)

### be() - client & server
Browser is also called client. Node.js is the language of back-end. Node.js (Danny de Vries, 2020)

### Package Assignment
Setup for a package.json file:
```npm init``` 
Package installation:
```npm install <pkg>``` 

## Week 3
### HTTP response status codes
"HTTP response status codes indicate whether a specific HTTP request has been successfully completed. Responses are grouped in five classes: informational responses, successful responses, redirects, client errors, and servers errors. Status codes are defined by section 10 of RFC 2616." (MDN-medewerkers, 2019)

Code 1xx are informational responses, the process is still ongoing and the code shows the current activities.  
Code 2xx are successful responses, this shows that the process has successfully finished.  
Code 3xx are redirection messages, "redirection is triggered by a server sending a special redirect response to a request" (MDN contributors, 2020).
Code 4xx are client error responses, this shows that the process has failed due to client error.
Code 5xx are server error responses, this code shows as well that the process has failed, but due to a server error. (MDN-medewerkers, 2019), (“HTTP Status Codes — httpstatuses.com,” n.d.).

### Request methods
Request methods are an indication to a desired action that needs to be performed for a given request. 
"GET - The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.  
HEAD - The HEAD method asks for a response identical to that of a GET request, but without the response body.  
POST - The POST method is used to submit an entity to the specified resource, often causing a change in state or side effects on the server.  
PUT - The PUT method replaces all current representations of the target resource with the request payload.  
DELETE - The DELETE method deletes the specified resource.  
CONNECT - The CONNECT method establishes a tunnel to the server identified by the target resource.  
OPTIONS - The OPTIONS method is used to describe the communication options for the target resource.  
TRACE - The TRACE method performs a message loop-back test along the path to the target resource.  
PATCH - The PATCH method is used to apply partial modifications to a resource." (MDN contributors, 2020a)

### Widdleware
Middleware is the software between an operating system and the applications running on it. Basically, Middleware functions as a hidden translation layer, enabling communication and data management for distributed applications. It is also referred to as 'plumbing' (piping) because it connects two applications so that data and databases can be easily passed through the 'pipe'. Middleware allows requests to be executed, such as submitting forms via a web browser or having the webserver return dynamic web pages based on a user profile. (“Wat is Middleware - Definitie en voorbeelden,” n.d.)
Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next. 
Middleware functions can perform the following tasks: Execute any code, make changes to the request and the response objects, end the request-response cycle and call the next middleware function in the stack. If the middleware function does not end, it must call next to pass the control to the next middleware function.
(“Using Express middleware,” n.d.)

# Front-end Development
## Week 1
### Desk Research Progressive Enhancement

### Dating App ideas
* Match based on what kind of books they like and what they read or currently reading.
* Match based on what kind of plants they own, maybe in categories: beginner, intermediate, experienced, and plant healer. More funny and awesome names based on the plants they own, how many, and how experienced.
* Games

### Job story
Feature: Chat
V0.1
Situation: "When I meet someone online "  
Motivation: "I want to be able to get the know them, "  
Expected Outcome: "so I can make a decision if this is the right person for me. "  
(Cohn, 2019)

Feedback Janno: "I want to be able to select one of my matches and start a private conversation with this person" 
https://socket.io/get-started/chat/
"jouw frontend feature zou dan bestaan uit een lijst met gebruikers die jou geliked hebben waarvan jij hen ook. Je kan dan op een gebruiker klikken waarna je een private chat window te zien krijgt en kan chatten met elkaar"

V0.2
"When I've been matched online with someone I want to start a private conversation to get to know them, so I can make a decision if this is the right person for me. "

Wireflow V0.1
![Wireflow V0 1](https://user-images.githubusercontent.com/32294490/81867779-8f862e00-9571-11ea-88ca-66f6f499311c.jpeg)

### Eloquent JavaScript - chapter 13 and 14

# Project: Tech
## Week 1
### Desk Research - Progressive Enhancement
Progressive enhancement (PE) is a strategy for designing on the web that emphasizes core web page content first. This will allow everyone even if the CSS or JavaScript are not working too see the content, this will not break the webpage.
The PE strategy consists of the following core principles:
* Basic content should be accessible
* Basic functionality should be accessible
* Sparse, semantic markup contains all content
* Enhanced layout is provided by linked CSS
* Enhanced behavior is provided by linked JavaScript
* End-user web browser preferences are respected

Example: Web Fonts, they are beautiful to use but when a network is slow it will degrades the user experience. In any case showing content is more important that to wait for web fonts.
(Dubey, 2018)

### Style Guide
[Style Guide.pdf](https://github.com/AsaMarjew/Dating-app/files/4598407/Style.Guide.pdf)
![Style Guide](https://user-images.githubusercontent.com/32294490/81401597-f483f300-912f-11ea-8f1b-6f714b19e5e8.jpg)

### Octocat
How to create Github Pages
1. Go to ```Settings```
2. Scroll down to Github Pages
3. Turn it on on master branch
4. Copy link in a browser  

Branches
A single branch should represent a single new feature or bug fix. This reduces confusion among contributors when branches are only active for a few days before they’re merged 📖 into the master branch.

Pull request
Is the feature in your branch done? Request a Pull request to commit these changes to the master branch.
From the "Pull requests" tab, click New pull request  
In the "base:" drop-down menu, make sure the "master" branch is selected  
In the "compare:" drop-down menu, select "my-slide"  

# Cheat Sheet Bash Commands
```cm Desktop/``` Navigate to  
```ls``` The curretcontent   
```cm Desktop/``` Navigate to  
```cm Desktop/``` Navigate to  
```cm Desktop/``` Navigate to  
```cm Desktop/``` Navigate to  
```cm Desktop/``` Navigate to  
```cm Desktop/``` Navigate to  

# Sources
* Ardian, R. (2019, September 11). The Best Node.js Boilerplate to Speed Up Your Project Development. Retrieved May 10, 2020, from https://medium.com/better-programming/best-node-js-boilerplate-to-speed-up-your-project-development-a9eca7b07f90

* Cohn, M. (2019, October 30). Job Stories Offer a Viable Alternative to User Stories. Retrieved May 8, 2020, from https://www.mountaingoatsoftware.com/blog/job-stories-offer-a-viable-alternative-to-user-stories

* Danny de Vries. (2020, January 16). be() - client & server. Retrieved May 10, 2020, from https://www.youtube.com/watch?v=HAE-iYJ8_14

* Differences between Node.js and the Browser. (n.d.). Retrieved May 10, 2020, from https://nodejs.dev/differences-between-nodejs-and-the-browser

* Dubey, P. (2018, November 7). What is Progressive Enhancement, and why it matters. Retrieved May 7, 2020, from https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

* freeCodeCamp.org. (n.d.). Retrieved May 10, 2020, from https://www.freecodecamp.org/learn/apis-and-microservices/managing-packages-with-npm/how-to-use-package.json-the-core-of-any-node.js-project-or-npm-package

* HTTP Status Codes — httpstatuses.com. (n.d.). Retrieved May 24, 2020, from https://httpstatuses.com/

* Introduction to Node.js. (n.d.). Retrieved May 10, 2020, from https://nodejs.dev/introduction-to-nodejs

* MDN contributors. (2020a, February 1). HTTP request methods. Retrieved May 24, 2020, from https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods

* MDN contributors. (2020, February 9). Redirections in HTTP. Retrieved May 24, 2020, from https://developer.mozilla.org/en-US/docs/Web/HTTP/Redirections

* MDN-medewerkers. (2019, March 23). HTTP response status codes. Retrieved May 23, 2020, from https://developer.mozilla.org/nl/docs/Web/HTTP/Status

* The V8 JavaScript Engine. (n.d.). Retrieved May 10, 2020, from https://nodejs.dev/the-v8-javascript-engine

* Wat is Middleware - Definitie en voorbeelden. (n.d.). Retrieved May 25, 2020, from https://azure.microsoft.com/nl-nl/overview/what-is-middleware/