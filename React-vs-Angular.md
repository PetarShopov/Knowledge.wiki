# React vs Angular

## 1/.Main Difference

**Angular**
1. Is a full framework written in Typescript
1. Has a Regular DOM, which renders updates slower than React’s Virtual DOM
1. The rendered JavaScript and HTML maintains a physical separation
1. Utilizes Components: emerging web components standard
1. Data Binding: two-way
1. You must use TypeScript
1. Mobile: Ionic and Cordova are slower than React Native
1. Testing:  Jasmine & Mocha
1. Learning Curve is higher, but once you understand it you have an entire MVC framework
1. Scalability: easy to scale
1. Popularity: dropped since AngularJS (Angular 1)
1. Open source: GitHub stars: 40,963 / Contributors: 732 / Issue: 2,162
1. Size: larger, resulting in longer load times and performance on mobile
1. Used on: Google, Nike, Forbes, Upwork, General Motors, HBO, Sony


**React**
1. Just a small view library
1. Has a Virtual DOM, which renders updates faster than Angular’s Regular DOM
1. Uses JSX, which combines markup and logic in the same file (making components easier to read)
1. Components: emerging web components standard
1. Data Binding: one-way
1. You Can use ES6/7 JavaScript, although you can use Typescript or Flow if you so choose
1. Mobile: React Native is faster than Angular’s solutions
1. Testing: Jest & Enzyme
1. Learning Curve is lower, but you only get the view. Because of this, you’re going to have to learn a slew of 3rd party libraries. Ex. State management (Redux or MobX), Asynchronous calls (react-promise, react-thunk, or react-saga), etc.
1. Scalability: is more testable, so also easy to scale
1. Popularity: has increased exponentially
1. Open source: GitHub stars: 111,927 / Contributors: 1,242 / Issues: 287
1. Size: smaller than Angular, so a bit faster
1. Used on: Facebook, Airbnb, Uber, Netflix, Instagram, Whatsapp, Dropbox
1. React Fiber will increase the speed of React dramatically

## 2/.Architecture 
### Framework vs. Library
Angular and React have many similarities and many differences. One of them is that Angular is a full-fledged MVC framework and React is merely a JavaScript Library (just the view). Let me elaborate. Angular is considered a framework because it offers strong opinions as to how your application should be structured. It also has much more functionality “out-of-the-box”. You don’t need to decide which routing libraries to use or other such considerations – you can just start coding. However, a drawback is that you have less flexibility – you must use what Angular provides.

Angular provides the following “out of the box”:

* Templates, based on an extended version of HTML
* XSS protection
* Dependency injection
* Ajax requests by @angular/HTTP
* Routing, provided by @angular/router
* Component CSS encapsulation
* Utilities for unit-testing components.
* @angular/forms for building forms

React, on the other hand, gives you much more freedom. It only provides the “view” in MVC – you need to solve the M and C on your own. Due to this, you can choose any of your own libraries as you see fit. You will end up using many independent, fast-moving libraries. Because of this, you will need to take care of the corresponding updates and migrations by yourself. In addition, each React project is different and requires a decision requiring its folder hierarchy and architecture. Things can go wrong much more easily due to this.

React provides the following “out of the box”:

* Instead of classic templates, it has JSX, an XML-like language built on top of JavaScript
* XSS protection
* No dependency injection
* Fetch for Ajax requests
* Utilities for unit-testing components
Some popular libraries to add functionality are:
* React-router for routing
* Redux or MobX for state management
* Enzyme for additional testing utilities