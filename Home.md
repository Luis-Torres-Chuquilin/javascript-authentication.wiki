Welcome to the javascript-authentication wiki!


Basically, 
Actions answer with an Object { type: "TYPE_NAME", payload: {"DATA"} } 
Thunks dispatch this Actions sending this object to the Reducer.
The Reducer (having an initial state) receives the Action Object, matching the type and updating the state with the payload.
Then we can access this State Globally. 
# REDUX

## Reducers
Manage the States
## Selectors
Selectors call the states to have the  Updated States

## Thunks
Thunks have the side logic and call the Actions that call the Reducers that update the states.

