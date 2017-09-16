# DOJO REACT

### Welcome to the DojoReact wiki! Here you will learn some basics to create an application using React framework :smile: :octocat: 

First, NodeJs is needed, watch [here](https://docs.npmjs.com/getting-started/installing-node) for NodeJs installation guides.

Second, there is a library used to make React lovers life way easier, its called:
> create-react-app

To install it only the command `apt-get install -g create-react-app` is needed. 

[Here](https://github.com/facebookincubator/create-react-app) you will find more info about `create-react-app`

The first application to be done is a hello user webpage, yes, quite simple, anyway works to learn some basics about the framework.

The first step is use the command `create-react-app hello-user` to create the project with the name _hello-user_ , this may take a while :face_with_thermometer: 

Now use 
```
cd hello-user
npm start / yarn start
```
And go to _localhost:3000_ to see the app schema running.

Now, delete all the files in the _src_ folder, lets begin from 0.
> Keep the registerServiceWorker.js file

Create (or reuse) an _index.html_ file, and append a label with some id, like 
```
<div id="root"></div>
```
Create an _index.js_ file and write the needed imports:
```
import React from 'react'
import ReactDOM from 'react-dom'
import registerServiceWorker from './registerServiceWorker
import App from './App'
```
And use the ReactDOM to fill the index.html using the file App.js that will be created next.
Append the next line to make easier the deployment process.
`registerServiceWorker();`

Create an _App.js_ file, and begin with the libraries needed:
```
import React, {Component} from 'react'
```
Now create a class inside that file, with the corresponding `constructor` and _state_ values.
```
class App extends Component(){
 constructor(props){
 super(props))
 this.state = {
  value1: '',
  value2: '' ...
 }
̣}
```

Now create the views using the `render` method, and the return one, that are the ones that makes magic.

Keep in mind the declaration of the variables that are needed to make implementations.

As last step in this file, append the line `export default App` to retrieve the class created.

To make a second application,the NASA API to get the daily photo will be used, the api is available [here](https://api.nasa.gov/index.html#live_example) and also an Ajax framework is needed to make the calls, some are available in [this](http://andrewhfarmer.com/react-ajax-best-practices/) site.