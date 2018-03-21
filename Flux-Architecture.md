**React** is very powerful library for building SPA apps.It uses uni-directional data flow. Communication between components happens in two ways:
* By passing props – from parent to child. 
* By passing event handlers – from child to parent.

However, if the app becomes big and a lot of nested components emerge, it gets tricky to keep track of everything.In order to fix this we will use **Flux**. How Flux helps us:
* It changes how data enters our application
* It changes how components gets or sets data

Flux comes from Facebook and it's not a framework. It is rather a solution to a common problem. It makes our data flows in single direction and helps adding new functionality without making complex apps. In **Flux** we separate our application in the following way
* Actions
* Dispatcher
* Stores
* Views

Each of them has a single purpose
### Actions

* Objects we create when some of the state changes
* Each action has type property showing what type of action it is
* And any other properties allowing the state to change
```js
let action = {
type: "CREATE_TODO",
title: "Go shopping"
}
```
### Stores

* Actions are dispatched to stores
* They are responsible for managing the application's data
* They provide methods for accessing the data but not for changing it
* If you want to change the data, you need to create an action and dispatch it to the store

### Dispatcher

* It is responsible for dispatching all actions to all stores
* You can't dispatch an action without going through the dispatcher

When we trigger an action, the dispatcher will get notified. The dispatcher will be able to deal with possible dependencies between stores. It is possible that a certain action needs to happen before another. The dispatcher allows us to achieve this.

At the simplest level, actions can just pass the message to the dispatcher as is. They can also trigger asynchronous queries and hit the dispatcher based on the result eventually. This allows us to deal with received data and possible errors.

Once the dispatcher has dealt with an action, the stores listening to it get triggered. As a result, it will be able to update its internal state. After doing this, it will notify possible listeners of the new state.

### Flux Dataflow

This completes the basic unidirectional, yet linear, process flow of Flux. Usually, though, the unidirectional process has a cyclical flow and it doesn't necessarily end. The following diagram illustrates a more common flow. It is the same idea again, but with the addition of a returning cycle. Eventually, the components depending on our store data become refreshed through this looping process.

![flux](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Flux/flux.png)
Cyclical Flux dataflow

The approach does come with its benefits. Given the flow is always in a single direction, it is easy to trace and debug. If there's something wrong, it's somewhere within the cycle.

Better yet, we can consume the same data across our application. You will just connect your view to a store and that's it. This is one of the great benefits of using a state management solution.

### Advantages of Flux

Even though this sounds a little complicated, the arrangement gives our application flexibility. We can, for instance, implement API communication, caching, and i18n outside of our views. This way they stay clean of logic while keeping the application easier to understand.

Implementing Flux architecture in your application will actually increase the amount of code somewhat. It is important to understand that minimizing the amount of code written isn't the goal of Flux. It has been designed to allow productivity across larger teams. You could say that explicit is better than implicit.



