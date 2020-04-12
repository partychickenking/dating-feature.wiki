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
[Bron](https://eloquentjavascript.net/18_http.html)
# Week 4
Prototypes in JavaScript
Hoisting
Higher Order Functions
Closures
# Week 5

# Week 6

