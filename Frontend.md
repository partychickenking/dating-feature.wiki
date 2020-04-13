# Contents
| Week | Contents |
| --- | --- |
| [Week 1](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-1) | Progressive Enhancement, Job stories, Breakdowns & Articles |
| [Week 2](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-2) | Best practises, Workload & Codeplan |
| [Week 3](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-3) | Articles & Animation register/login page |
| [Week 4](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-4) | Hoisting, Higher-order functions, Prototyping & Closures |
| [Week 5](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-5) | Custom radio buttons |
| [Week 6](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-6) | Recursion, Execution context, Custom css properties & Tab icon |
| [Week 7](https://github.com/partychickenking/dating-feature/wiki/Frontend#week-7) | Sliding form |

# Week 1

## Progressive Enhancement
Bij Progressive Enhancement (letterlijk vertaald: progressieve verbetering) is het de bedoeling dat je een duidelijke baseline hebt. Hierbij staat de kerninformatie centraal. Als de content helemaal helder is kun je functionaliteiten gaan toevoegen (zie plaatje hieronder).

![partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0](https://user-images.githubusercontent.com/55750126/74316024-f29cd480-4d78-11ea-818c-d21684fa1f60.gif)

Dit doen we zodat devices die niet beschikken over bepaalde functionaliteiten ook de content kunnen lezen. Het aantal devices op het internet is enorm gegroeid. Er zijn veel nieuwe bij gekomen, maar we moeten ook rekening houden met de oudere devices. 

Daarnaast is het semantisch correcter, omdat je een duidelijke structuur krijgt.

## Job stories

_**Wanneer ik op een dating site zit, wil ik een profiel aan kunnen maken, zodat mensen weten wie ik ben en wat mijn interesses zijn.**_

Wanneer ik op een dating site zit, wil ik tips krijgen over hoe ik de persoon het beste kan benaderen, zodat ik zelfverzekerder over kom.

Wanneer ik aan het chatten ben op een dating site, wil ik dat mogelijk aanstotende content wordt verwijderd, zodat ik geen vieze plaatjes hoef te zien.

Wanneer ik iemand op een dating site heb gevonden, wil ik kunnen communiceren met die persoon, zodat ik kan kijken of de persoon bij mij past.

Wanneer ik op een dating site zit, wil ik mensen kunnen liken, zodat die mensen weten dat ik interesse in hen heb.

Wanneer ik op een dating site zit, wil ik weten wie mij heeft bekeken en geliked, zodat ik hen mogelijk terug kan liken.

Wanneer ik op een dating site zit, wil ik dat fake accounts verwijderd worden, zodat ik geen tijd verspil aan nep accounts.

## Html, CSS en Javascript breakdowns

![breakdowns](https://user-images.githubusercontent.com/55750126/74325066-4d89f800-4d88-11ea-8569-527ab1347abb.jpg)

## eloquent Javascript Chapter 13

_Hypertext Transfer Protocol_ (HTTP) is a protocol for retrieving named resources (chunks of information, such as web pages or pictures).

The _Transmission Control Protocol_ (TCP) is a protocol that addresses this problem. All Internet-connected devices “speak” it, and most communication on the Internet is built on top of it.

protocol [http://] server [eloquentjavascript.net] path [/13_browser.html]


_encrypted _HTTP starts with HTTP**S**

Machines connected to the Internet get an _IP address_, which is a number that can be used to send messages to that machine, and looks something like 149.210.142.219 or 2001:4860:4860::8888. 

_Stukjes tekst van de website eloquentjavascript.net_
[eloquentjavascript.net](https://eloquentjavascript.net/13_browser.html)

[Bron](https://eloquentjavascript.net/13_browser.html)

## eloquent Javascript Chapter 14
We call a data structure a tree when it has a branching structure, has no cycles (a node may not contain itself, directly or indirectly), and has a single, well-defined root. In the case of the DOM, document.documentElement serves as the root.

![githubwiki](https://user-images.githubusercontent.com/55750126/74314885-946ef200-4d76-11ea-83d8-d2898ae1b30c.jpg)
![githubwiki1](https://user-images.githubusercontent.com/55750126/74314887-95078880-4d76-11ea-9159-0ace684c046c.jpg)

Given a string, createTextNode gives us a text node that we can insert into the document to make it show up on the screen.

```css
<p data-classified="secret">The launch code is 00000000.</p>
<p data-classified="unclassified">I have two feet.</p>

<script>
  let paras = document.body.getElementsByTagName("p");
  for (let para of Array.from(paras)) {
    if (para.getAttribute("data-classified") == "secret") {
      para.remove();
    }
  }
</script>
'''


**Styling in JS**
```js
`<p><a href="#">Normal link</a></p>`
`<p><a href="#" style="color: green">Green link</a></p>`
```


**Positioning and animating**
```bash
<p style="text-align: center">
  <img src="img/cat.png" style="position: relative">
</p>
<script>
  let cat = document.querySelector("img");
  let angle = Math.PI / 2;
  function animate(time, lastTime) {
    if (lastTime != null) {
      angle += (time - lastTime) * 0.001;
    }
    cat.style.top = (Math.sin(angle) * 20) + "px";
    cat.style.left = (Math.cos(angle) * 200) + "px";
    requestAnimationFrame(newTime => animate(newTime, time));
  }
  requestAnimationFrame(animate);
</script>
```

[Bron](https://eloquentjavascript.net/14_dom.html)

# Week 2
## Best practises
**html**
* It is important to have an alt attribute for validation and accessibility reasons. The alt attribute provides context to screen readers.
* Don't use a DIV element if it is not required. This way the html page has more semantic meaning.
* Do not mix css and javascript with html. Keep the files separate.

**CSS**
* Don't use display: none, rather use width: 0 and opacity 0 for validation and accessibility reasons.
* Do not use camelCase to name classes or id's. Use dashes instead (camel-case).
* Use comments in your style file, so other people can read your code easily and edit it.

**Javascript**
* A function should only have one thing to do, this concept is called pure functions.
* Call every function in the begin of the file, so other people can immediatly see what functions are being used.
* Use camelCase to name certain things. Also, you can seperate multiple Javascript files (by using required) so the file becomes more readable.

## Workload

| Html | Css | Javascript | wiki |
| --- | --- | --- | --- |
| 16 hours | 16 hours | 60 hours | 8 hours |
## Codeplan

![csshtml](https://user-images.githubusercontent.com/55750126/75244255-c434e580-57cb-11ea-9734-81d9214fc8de.jpg)

On the left you can see my design without css. Progressive enhancement means every device can use it, even when it has no css. When you add css to my design, the page remains the same, and the fieldsets slide in. This is more user friendly, since the user doesn't need to swipe all the way down. It also uses progressive disclosure, because you don't overload the user with too much information at once.

![js](https://user-images.githubusercontent.com/55750126/75244257-c4cd7c00-57cb-11ea-9e3b-6d4e6f9d4b7d.jpg)

When I add Javascript, a progress bar appears. I do this so the user knows how far he is in the progress. Javascript also makes it possible to sign up or create an account.
# Week 3
## eloquent Javascript Chapter 15
Some programs work with direct user input, such as mouse and keyboard actions. It comes in real time, and the program is expected to respond to it as it happens. To be able to react to keypresses, you would have to constantly read the key’s state so that you’d catch it before it’s released again.

A solution to this would be putting the keypress in a queue. A program can then check for new events and react. 

An even better solution would be to actively notify our code when an event occurs.
```html
<p>Click this document to activate the handler.</p>
<script>
  window.addEventListener("click", () => {
    console.log("You knocked?");
  });
</script>
```
When a key on the keyboard is pressed, your browser fires a "keydown" event. When it is released, you get a "keyup" event.
```html
<p>This page turns violet when you hold the V key.</p>
<script>
  window.addEventListener("keydown", event => {
    if (event.key == "v") {
      document.body.style.background = "violet";
    }
  });
  window.addEventListener("keyup", event => {
    if (event.key == "v") {
      document.body.style.background = "";
    }
  });
</script>
```
Scrolling can be detected with the "scroll" event, and focus changes can be detected with the "focus" and "blur" events. When the document finishes loading, a "load" event fires on the window.
```html
<p>Name: <input type="text" data-help="Your full name"></p>
<p>Age: <input type="text" data-help="Your age in years"></p>
<p id="help"></p>

<script>
  let help = document.querySelector("#help");
  let fields = document.querySelectorAll("input");
  for (let field of Array.from(fields)) {
    field.addEventListener("focus", event => {
      let text = event.target.getAttribute("data-help");
      help.textContent = text;
    });
    field.addEventListener("blur", event => {
      help.textContent = "";
    });
  }
</script>
```
[Bron](https://eloquentjavascript.net/15_event.html)

## eloquent Javascript Chapter 18
If you type eloquentjavascript.net/18_http.html into your browser’s address bar, the browser first look up the address of the server and tries to open a TCP connection to it. If the server exists and accepts the connection, the browser might send something like this:

```cmd
GET /18_http.html HTTP/1.1
Host: eloquentjavascript.net
User-Agent: Your browser's name
```
The server will probably respond with something like
```cmd
HTTP/1.1 200 OK
Content-Length: 65585
Content-Type: text/html
Last-Modified: Mon, 08 Jan 2018 10:29:45 GMT

<!doctype html>
... the rest of the document
```
The interface through which browser JavaScript can make HTTP requests is called fetch. Since it is relatively new, it conveniently uses promises (which is rare for browser interfaces).
```js
fetch("example/data.txt").then(response => {
  console.log(response.status);
  // → 200
  console.log(response.headers.get("Content-Type"));
  // → text/plain
});
```

[Bron](https://eloquentjavascript.net/18_http.html)

## Animation register/login page
![input](https://user-images.githubusercontent.com/55750126/74418320-7ec9fd00-4e48-11ea-8cc7-1f132da38b87.gif)

For the register/login page I wanted to create a animation I have seen before and found very useful (UX-wise). I wanted to merch the placeholder and label by using an animation when the user clicks an input. I tried it myself at first but I used [this video](https://www.youtube.com/watch?v=IxRJ8vplzAo&t=902s) after a couple fails.
```css
/*After cannot be used on the input, because you cannot add content to an input*/
.invoer-veld .labelAnimation::after{
    content: "";
    position: absolute;
    left: 0px;
    bottom: -1px;
    height: 100%;
    width: 100%;
    border-bottom: 3px solid blueviolet;
    width: 0%;
    transition: all 0.3s ease;
}

.invoer-veld input:focus + .labelAnimation::after, .invoer-veld input:valid + .labelAnimation::after{
    width: 100%;
}
```
This is a code snippet for the animation. In the video they use translateX to animate the bottom line. I changed this to width, because this made more sense to me, but also because i watched [this video](https://www.youtube.com/watch?v=N5EW4HnF6FU) about animations.

# Week 4
## Prototyping
Prototypes are methods given with objects. Every function has a prototype property added to it when it's created, this is an object where methods are attached in the object. Prototypes can be found in the console when you call out an object, open it's properties and see a folder called __proto__. This is where the methods are stored. Methods can also be added to the prototypes.
```js
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}
```

## Hoisting
Hoisting is a concept in Javascript that talks about Javascript helping you out a bit. For example, You can type
```js
start();

function start() {
  console.log('I still work ;D');
}
```
This code isn't quite right, since you're calling a function that doesn't exist yet. Javascript will automatically make it
```js
function start() {
  console.log('I still work ;D');
}

start();
```

## Higher-order functions
A higher-order function is a function that either accepts a function as an argument or returns a function. The easiest example of a function that accepts a function as an argument is
```js
document.addEventListener("click", start);

var function start() {
  alert("Thanks for clicking");
}
```
However, a function that returns a function looks like this
```js
function createMultiplier(multiplier) {
    return function(x) {
        return x * multiplier
    }
}

let doubleMe = createMultiplier(2)
let tripleMe = createMultiplier(3)
let quadrupleMe = createMultiplier(4)

console.log(doubleMe(10))
```
This is very usefull if you've got a function that is used multiple times but slightly different. This way you don't have to write the function all over again.

## Closures
Closure is a concept in Javascript that talks about what works where. For example, everything written in the global scope or window can be used everywhere. However, things that are written in a function scope can not be used everywhere. Look for example at this code:
```js
const globalScope = 'This works everywhere!';

var start = function() {
  const functionScope = 'Dit werkt niet in de globalscope, wel in de function scope';
  console.log(globalScope);
}

console.log(functionScope);
start();

// this outputs: 'This works everywhere!' and undefined
```


# Week 5

## Radio buttons
For the registration page I only want the images to show, instead of an image with a radio button. To do this, i used [this source](https://stackoverflow.com/questions/17541614/use-images-instead-of-radio-buttons) from stackoverflow. I use this method for accesibility, since using display: none; on radio buttons causes a lot of trouble for screenreaders.
```css
/* HIDE RADIO */
[type=radio] { 
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

/* IMAGE STYLES */
[type=radio] + img {
  cursor: pointer;
}

/* CHECKED STYLES */
[type=radio]:checked + img {
  outline: 2px solid #f00;
}
```

```html
<label>
  <input type="radio" name="test" value="small" checked>
  <img src="http://placehold.it/40x60/0bf/fff&text=A">
</label>

<label>
  <input type="radio" name="test" value="big">
  <img src="http://placehold.it/40x60/b0f/fff&text=B">
</label>
```
# Week 6
## Recursion
In Javascript, there is a thing called recursion. They occur in (for example) recursive functions, which means they sort of loop over each other. I've watched [this video](https://www.youtube.com/watch?v=vLhHyGTkjCs) about recusion and it's quite clear now.
```js
const factorial = (n) => {
    if (n == 1) {
      return 1;
    } else {
        return n * factorial(n-1);
    }
}
const answer = factorial(3);
```
For example, we pick this code from the video. Good to know beforehand: a factorial number 3 means 3*2*1=6. To demonstrate this we got the code above. The 3 will go through the function and come out as 2, because 2 == 1 comes out as false. Now it will go through again as 2 and again comes out as false, so it becomes one. The one makes true for the first time so it will return one. The fact that the function is used multiple times but does have a stop in the end is called recursion.

## Execution context
Execution context is a concept in javascript that's about the enviroment space you're working in. When you're working in javascript, you can say it runs a command like
```js
let window = new window();

console.log(window); //these commands both give the same output
console.log(this);
```
We call this the global scope. The global scope can be divided in 3 'call stacks'. The This binding, variable environment and lexical environment. The lexical enviroment consists of 3 enviroments.

1. {this here}Block scope
2. Global scope <script>this here</script>
3. Function scope: function test() {this here}

Variable environment is a place where you create your variable. However the This keyword keyword can be refering to different execution contexts in different scopes. It's not always refering to the scope it is in.

The global scope is the first layer in javascript. The next layer is called the function scope.The function scope also has 3 call stacks which are the same exept for the this keyword. If the function looks like this code this equals the scope the function is in, so window/global scope.
```js
<script>
      function Fa() {this.x = 1}
      Fa();
      window.x; //1
</script>
```

## Using CSS custom properties
To make my application more customizable I decided to use custom properties. This is how it works. First, you want to declare your variables.
```css
:root {
  --text-color: yellow;
}
```
After this you can call for this variable by typing the code below. You can also add a fallback color.
```css
h1.title {
    color: var(--text-color, orange);
}
```
Note that this doesn't work on Internet Explorer, so a fallback is a good idea.

[Bron](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

## Add a tab icon
Since im already learning a lot of new things, I was also wondering how to implement a tab icon. Suprisingly this is the most easiest thing I've ever done in code. In the code below you can see I'm using the link element and I'm adding a href to the path of the image.
```html
<head>
    <link rel="shortcut icon" type="image/png" href="images/heart.svg">
    <title>Cherish</title>
</head>
```

# Week 7
## Sliding form
For the register/login page, I wanted to challenge myself and not go for the basic option. I wanted to try some css effects and also a bit of Javascript. I used [this video](https://www.youtube.com/watch?v=mUdo6w87rh4) to help create an awesome desktop version.
