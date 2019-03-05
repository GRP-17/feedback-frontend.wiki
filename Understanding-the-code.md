# Understanding the code

***

# React coding

## Intro

Our code is not that advanced in terms of react coding. So once you understand react you will be able to understand what each part does.

React coding is basically about creating custom html tags (called components), however these tags are written in JavaScript (as is all parts of a react app). Then the JavaScript is converted into html tags and injected into a html document (which usually contains nothing but a root `<div>` in the `<body>`).

Each component has a `return ()` which contains the output html you want to display.

```javascript
return(
  <p>
    Hello World
  </p>
)
```

The components can be created as classes (part of ES6, a version of JavaScript, I think) or as just functions.  

## Classes

Classes are for 'stateful' components, meaning they have data they need to keep track of and need multiple functions.

They require you to encapsulate the `return ()` inside a `render () {}` method.

```javascript
export default class Dashboard extends Component {
  render () {
    return(
      <p>
        Hello World
      </p>
    )
  }
}
```
### `...extends Component`
They always have to extend Component which is a React class that needs to be imported.

`import { Component } from 'react'`

However every react component needs to also `import React from 'react'` so they are often combined into one statement.

`import React, { Component } from 'react'`

p.s. the import statements like other languages are usually at the top. 


***

 
### `export default ...`

This exports the component so that it can be used in other Components. Much the same as Classes/Objects in Java are used in other Objects.


***


## Functions

Function implementation is for 'stateless' components, meaning they are pretty basic... usually just taking in some data (get onto this later using `props`) and displaying it in its `return()` html.

```javascript
function RatingPerDay() {
  return (
    <p>
      Hello World
    </p>
  )
}
```

note there is no `render () {}` wrapper method (because functions can't have functions within them and naturally have a return).

## Life Cycle Methods 
(only for classes, as functions can't contain methods like we discussed already).

Life Cycle methods are predefined methods for components in react which are automatically called on specific actions. 
For example:
```javascript
constructor(props) { //ignore props for now - just used to pass in  
  super(props)
  ...
}
``` 

`constructor() {}` is called when a class component is made. super(props) is called because in ES6 super() must be called in the constructor of all sub classes!

and

```javascript
componentDidMount() {
    this.getData() // This just calls a method named get data. Can ignore.
  }
```
`componentDidMount() {}` is called when the component successfully 'mounts' (is injected into the html, I think), thus it can be used to pre-load data from the back-end before the html is displayed.

## State

State is obviously only considered in stateful components, so only class components.

`this.state` is a variable that is used to hold any data that the class needs to remember/hold. It holds a JavaScript Object, which is similar to JSON. 

```javascript
{
  key: value,
  key2: value
}
```
### Initialising the state

For example we might hold a `message` variable there.

```javascript
export default class Dashboard extends Component {
  constructor(props) {
    super(props)
    this.state = {
      message: "Hello World" 
    }
  }
```

We can use the constructor to set the default values of the state
(I think there is another way with just doing `state = {}` directly in the class). 

### Updating the state

To update a state variable we use:

```javascript
this.setState({
  message: "Goodbye Universe"
})
```
note this will NOT change another state variables (they will stay as they are).

