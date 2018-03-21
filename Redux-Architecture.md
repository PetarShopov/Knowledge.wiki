### Redux

* Predictable state management
* Enjoyable developer workflow
* Pure functions
* First class level support for Angular
* Comes with TypeScript bindings

### Redux state

* Single source of truth
* State is read only
* Pure functions drive state changes
* Unidirectional data-flow
* Warning – do not use it for simple applications! It's overkill!

### Introduction to Redux

![redux](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Redux/redux.png)

Mostly used with React, Redux is a storage facility that helps JavaScript applications to manage state. Note that I started the introductory sentence with "Mostly used". What I mean is that we do not have to use Redux with React. We don't even need a browser to use Redux. We can use it to control the state of a Node.js backend application, for example.

The biggest advantage of Redux is that this facility works as the single source of truth for our data. That is, whenever we want to know the state of our application, we have to look into a single place, the Redux Store. Another advantage of Redux, as we will see in the next section, is that to manage the state, we have only to deal with simple objects and pure functions. Redux does not rely on fancy, extensive APIs. It is quite the opposite actually.

To learn how to properly use Redux, we have to understand three basic concepts of this library. The first one is called store. When using Redux to manage our state, we let it keep an updated version of this state in the store. This is the main purpose of this piece of Redux. The store exists to hold (store) the current state of our data and to become the single source of truth.

The second concept is called reducer. Reducer is nothing but a pure function that gets our app's current state and generates a new state based on an action. Actions are the third concept that we are interested in. To define an action to be applied to our state, we simply create an object with a type and any arbitrary number (0..N) of properties.

For example, we can have as the current state a simple JavaScript object that contains a person’s name. To change this state (object), we use a reducer that, based on an action, updates the person with arbitrary data. The following code snippet illustrates these concepts.
```js
const BIRTHDAY_UPDATE = 'BIRTHDAY_UPDATE';
const initialState = {name: 'Bruno Krebs'};

function reducer(state, action) {
    const { birthday } = action;
    switch (action.type) {
        case BIRTHDAY_UPDATE:
            return {
                ...state,
                birthday
            };
        default:
            return state;
    }
}

const updateAction = {
    type: BIRTHDAY_UPDATE,
    birthday: new Date(1984, 10, 20)
};

const newState = reducer(initialState, updateAction);

console.assert(initialState.birthday === undefined, 'Initial state must not be changed');

console.assert(
    newState.birthday !== undefined &&
    newState.birthday.getTime() === new Date(1984, 10, 20).getTime(),
    'New state must contain 1984/10/20 as the birthday'
);
```
In the snippet exhibited, we can see that we use the `initialState` to generate a `newState`. This new state is the product of calling the reducer function with the `updateAction` object and the `initialState`. After passing the state and the action to the reducer, we get a new state where we can still find the name of the person, and the new `birthday` property correctly applied.

Although simple, the code snippet used above shows another concept that is quite important when using Redux. The state **does not** change. What happens is that we have to generate a new state (or return the same) when using Redux. The pros of creating new states instead of updating the current one is that, by following this paradigm, we enable traceability in our application's state. By enabling traceability, we also enable other great features like the possibility to time travel.

After understanding these three concepts (well, four with state immutability), we are ready to start using Redux in practice. In the following sections, we are going to create a small Node.js script that uses Redux to manage state.

