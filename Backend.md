# Week 1
## Introduction to node.js
Node is an open-source environment where you can use Javascript to write server-side code. It runs the V8 javascript engine, the core of google chrome, outside of the browser. You can use modules from NPM as a shortcut for certain codes and functions. 

**Setting up a server by using the HTTP module from NPM**
```js
const http = require('http')

const hostname = '127.0.0.1'
const port = process.env.PORT

const server = http.createServer((req, res) => {
  res.statusCode = 200
  res.setHeader('Content-Type', 'text/plain')
  res.end('Hello World!\n')
})

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`)
})
```
The createServer() method of http creates a new HTTP server and returns it. The server.listen tells us when the server is running, by giving us the feedback "Server running at http://127.0.0.1:8000". When we set the statusCode property to 200, it means we have a succesfull connection. We specify the format of what we send and then add content by using res.end.

## Differences between Node.js and the browser
Node.js and the browser both use Javascript as their program language. Despite this fact, there are alot of differences between the two.
It's not possible to use the document or window object in node.js. Only the browser has these objects. In node.js, you choose your own environment. This means you don't have to check if users can use your app. This also means you should use require() in node.js instead of import().
## The V8 javascript engine
V8 is the name of the JavaScript engine that powers Google Chrome and also node.js. Other browsers have their own Javascript engines: Firefox has SpiderMonkey, Safari has JavascriptCore and Edge has Chakra. V8 is written in C++, and it's continuously improved by backend developers. Modern JavaScript engines no longer just interpret JavaScript, they compile it.
## The Fundamentals
The HTML parser sees a <script> tag with a src to a Javascript page. The code gets loaded in, and you get a stream of bytes. The byte stream decoder decodes the stream of bytes as it’s being downloaded.
![visualizedjs](https://user-images.githubusercontent.com/55750126/75681575-27bf8700-5c94-11ea-94fb-0df2ea4b252a.gif)
The byte stream decoder makes characters out of the numbers. For example, 00660075006e006300740069006f006e becomes function. Function is a reserved keyword in Javascript. A token gets created and send to the parser.
![visualizedjs1](https://user-images.githubusercontent.com/55750126/75681577-28f0b400-5c94-11ea-8dc9-d82660a9dff5.gif)
The engine has two parsers: the pre-parser, and the parser. Some code isn't needed right away. This is the code the pre-parser takes care of.
![visualizedjs2](https://user-images.githubusercontent.com/55750126/75681578-28f0b400-5c94-11ea-9739-e6bddbd2f441.gif)
The parser sends code in AST form to the interpreter. The interpreter sends byte code to the machine and deletes the AST.
![visualizedjs3](https://user-images.githubusercontent.com/55750126/75681580-28f0b400-5c94-11ea-9519-ffe52bd25a7b.gif)
## Node principles
The first lesson was an introduction to node.js, our new workspace. The difference between node.js and html/javascript, is that you're working in a terminal. This means you don't have to link your Javascript to html.

**You don't have to do this**
```html
<script src="index.js"></script>
```
```js
console.log('Hello world!');
```

**Instead, you can type this in your terminal**
```bash
node index.js
```
Another thing I learned about is modules. You can require different Javascript files to make your application more organized. This brings us to npm. Npm is a site with alot of Javascript files that have a certain function.

**Index.js**
```js
var sum = require('./sum.js');
```

## Installing express and camelcase
First, you install npm. Then you will need to initialize it. You will get a series of questions to create a package.json file. It also creates a package-lock.json file. This file contains information about what npm packages you installed when creating the application. It will tell you what version it was and show you the sub packages. After we initialized npm we can install some packages. For examples, let's install express and camelcase.
```bash
npm install
npm init

npm install express
npm install camelcase
```
If we look into our package.json, we see some things about our repository. It tells you what is installed, where to begin (server.js), what license you're using and some links to important stuff like bugs and repository.
```json
{
  "name": "dating-feature",
  "version": "1.0.0",
  "description": "School project for Tech",
  "main": "server.js",
  "dependencies": {
    "camelcase": "^5.3.1",
    "express": "^4.17.1"
  },
  "devDependencies": {},
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node server.js"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/partychickenking/dating-feature.git"
  },
  "author": "partychickenking@gmail.com",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/partychickenking/dating-feature/issues"
  },
  "homepage": "https://github.com/partychickenking/dating-feature#readme"
}
```
To use camelcase (or any npm installed dependecies for that matter), you'll need to require the package and give it a variable. This code for example will say: meervoudigePersoonlijkheidsStoornis.
```js
var cc = require('camel-case')


console.log(cc('meervoudige-persoonlijkheids-stoornis'))
```

In order to use Express, you'll also need to require it first. After that, we can use .get('/', onhome). onhome calls for the function and will send 'Hello Client' to all the h1 using the method: res.send. '/' is the path the user enters the site. To create more paths we can use the method app.get(/about, onabout).
```js
const express = require('express')

express()
  .get('/', onhome)
  .get('/about', onabout)
  .listen(2000)

function onhome(req, res) {
  res.send('<h1>Hello Client</h1>\n')
}

function onabout(req, res) {
  res.send('<h1>Hello this is the about</h1>\n')
}
```
# Week 2
## Templating
This week we learned about dynamic templating. For this, I use ejs to template. You can also use pug or handlebars. We first need to install ejs. 
```bash
npm install ejs
```
After that, we need to create a new file called "view" (You can call this whatever you want but view is most commonly used). We need express to configure ejs to use it. Than we need to configure express to load templates from view. In the map view you can put index.ejs.
```js
app.set('views', 'view')
app.set('view engine', 'ejs')

const movies = {
    title: 'Titanic',
    regisseur: 'James Cameron',
    nominaties: '71'
}

app.get('/dynamic', (req, res) => {
    res.render('index',{data : movies})
})
```
Unlike html, in ejs you can use <%=> to write javascript inside it and give dynamic output.
```ejs
<h1>Dit is wat je hebt opgezocht: <%= data.title %></h1>
```
# Week 3
## Input
