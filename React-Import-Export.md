[What is React?](https://github.com/learn-co-curriculum/this-is-react-readme#what-is-react-1)

### `create-react-app`
```bash
$ npm start             #starts a server to run the react app on
```
Knowing React also opens doors to similar frameworks, such as React Native for building mobile apps.

In React apps, we write JSX - it looks like HTML, and uses a lot of HTML syntax. JSX lets us include JavaScript functions right along with the HTML, and also allows us to add in components, which are separate, self-contained chunks of JSX.
```js
class App extends Component {
  render() {

    return (
      // JSX goes here!
    )
  }
}
```
We will go into greater depth on things like extends Component, but for now, the key thing to understand is that all of the visible content of our app is contained within this App class.
Is possible to have multiple files that contain visible content, but App is at the top-most level, the parent component of our React app content.

Newer versions of react (`create-react-app` version 3.0.0) will have a function rather than a class:
```js
function App() {
  return (
    // JSX goes here!
  )
}
```

### Importing, Exporting, Component Chain

```js
import React, { Component } from 'react'
import moment from 'moment'
import ExampleComponent from './ExampleComponent'
import TestComponent from './TestComponent'

// class blah blah extends whatever, render something etc...

export default App
```
`import` pulls in specific content from the packages from the `node_modules` folder.
It also imports files from the same directory, like `./ExampleComponent`, which allows it to use <ExampleComponent /> in the render() method.
With the export line, we are allowing other files to import things from the `App.js` file. There are different types of exports, like **named exports** and **default exports**, but we will dive deeper into this topic later.

The line, `export default App` denotes that our App class is the main thing we want to export from our `App.js` file. You can have only one default export per file. If you take a look at one of the other JS files, `index.js`, you can see that at the top of the file, we are importing App from App.js (the .js is not included, but still implied). This is the **syntax to import something that is the default export of another file**:

```
import App from './App';
```

This structure of importing and exporting allows for files to **'chain'** together. `ExampleComponent.js` has an export statement as well (take the time to locate it), and is imported into `App.js`. Additionally, `App.js` is imported into `index.js`.

The `index.js` file doesn't have an export. It is the **'top'** of this chain.
```js
import React, { Component } from 'react';
import moment from 'moment';
import ExampleComponent from './ExampleComponent'
import TestComponent from './TestComponent'
// Add your code own within the return statement
class App extends Component {
  render() {
    return (
      // JSX goes here!
    );
  }
}
export default App;
```
```js
//src/index.js
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```
hint on how `index.js` and `index.html` connect to each other.
```html
<!-- public/index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <meta name="theme-color" content="#000000">
    <title> A React App</title>
  </head>
  <body>
    <noscript>
      You need to enable JavaScript to run this app.
    </noscript>
    <div id="root"></div>
  </body>
</html>
```

Using this structure, a lot of set-up is abstracted away. We do not need to deal with writing the HTML document or connecting it with JavaScript, as it is always the boiler plate code with `index.html`, `index.js`, and `App.js`.

### Fetch error handling
BEtter way to get humanly writte nerror back from APIs.
```
fetch("/api/foo")
  .then( response => {
    if (!response.ok) { throw response }
    return response.json()  //we only get here if there is no error
  })
  .then( json => {
    this.props.dispatch(doSomethingWithResult(json)) 
  })
  .catch( err => {
    err.text().then( errorMessage => {
      this.props.dispatch(displayTheError(errorMessage))
    })
  })
```