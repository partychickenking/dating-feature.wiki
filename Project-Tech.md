# Week 1
## Mogelijke features
* profiel aanmaken
* spelletjes spelen
* nude hider
* Bij iemand komen koken en eten
* Dubbel daten met een andere match
* Samen sporten of bewegende activiteit doen
* Een test sturen waarbij je kunt kijken hoe goed je bij elkaar past
* Dubbeldate met iemand die een huisdier heeft

## The case

In the first lesson Janno explained we needed to create a dating feature, which is going to be implemented in a dating-app. There are a few rules to this:
* Keep your wiki up-to-date
* The application must be designed mobile first
* The application is responsive
* The application is multi user (users should have different rights)

## Benchmark

**Wat wil de gebruiker doen?**
* De gebruiker wil een date vinden
* De gebruiker wil een relatie
* De gebruiker zoekt vermaak
* De gebruiker wilt kijken hoe goed hij of zij in de markt ligt
* De gebruiker is op zoek naar een 2de liefde
* De gebruiker is eenzaam
* De gebruiker is op zoek naar nieuwe sociale contacten
* De gebruiker wilt een leuk (gratis) uitje
* de gebruiker is nieuwsgierig naar het landschap van online daten


> Van de iets meer dan 1000 mensen die ik heb bevraagd over Tinder, bleek maar 55 procent daadwerkelijk af te spreken met matches. 45 procent had dus nog nooit een date gehad via de app. ~Elisabeth Timmermans

**Welke acties moet de gebruiker kunnen doen?**
* **Registreren**
* Profiel voltooien
* Mensen vinden
* Mogelijke extra's voor het account
* Berichten en foto's versturen en ontvangen

Voor mijn job story ga ik een log in scherm maken. Daarom heb ik bij Tinder gekeken, zodat ik kan zien wat zij doen. In het eerste scherm krijg je de optie om een account aan te maken, door middel van je telefoonnummer of met Facebook. Vervolgens laten zij wat huisregels zien waar je je aan moet houden bij het gebruik van de app. Wanneer je deze accepteert begin je met het aanmaken van je account. Je vult je voornaam en geboortedatum in.

![tinderflow](https://user-images.githubusercontent.com/55750126/74345032-bafc4f80-4dad-11ea-83b5-f719f0d3d7d8.jpg)

Vervolgens vul je in of je man of vrouw bent. Er zijn geen andere opties hiervoor. Wel kun je ervoor kiezen om dit privé te laten en dus niet op de profiel te weergeven. Ten slotte vul je in op welke opleiding je zit en upload je een paar foto's. Deze foto's kun je meteen maken of uit je galerij uitzoeken. Wanneer je dit hebt gedaan moet je je locatie aanzetten, zodat je de app kunt gaan gebruiken.

![tinderflow1](https://user-images.githubusercontent.com/55750126/74345035-bb94e600-4dad-11ea-8f62-567ff7cca538.jpg)

## Animatie inlog scherm
![input](https://user-images.githubusercontent.com/55750126/74418320-7ec9fd00-4e48-11ea-8cc7-1f132da38b87.gif)

Voor het inlogscherm wilde ik een leuke animatie om de ux te verbeteren. Hierbij wilde ik de placeholder en de label samenvoegen door middel van een animatie die ik wel vaker heb gezien bij andere apps. Ik ben eerst zelf aan de slag gegaan maar toen ik er niet uit kwam heb ik even op Youtube gekeken. Daar kwam ik [deze](https://www.youtube.com/watch?v=IxRJ8vplzAo&t=902s) video tegen.
```css
/*After kan niet worden gebruikt op de input, omdat je hier geen content aan kan toevoegen*/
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
Dit is een stuk code voor de animatie. In de video wordt gebruik gemaakt van translateX om de onderste lijn te animeren. Ik heb dit aangepast naar width, omdat dit voor mij logischer lijkt, maar ook omdat ik [deze](https://www.youtube.com/watch?v=N5EW4HnF6FU) video heb gekeken over animaties. Hoewel hij hier alleen moeilijkere animaties uitlegd, zegt hij dat width qua performance een betere optie is.

## Moodboard happn
![moodboardhappn](https://user-images.githubusercontent.com/55750126/74438233-f9574480-4e69-11ea-98ac-e5cfa26188d6.jpg)

## Style guide Dating app

![custom – 1](https://user-images.githubusercontent.com/55750126/74531878-1fdeb380-4f2e-11ea-9a5a-747abb53d863.jpg)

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
## Git
To link a file to your github repository, you first need to install Git. After you've succesfully installed Git, you need to initialize the file you're using. You can than add the files to some kind of qeue. It's a good idea to include a commit message. This allows you to see the history in github and documents the changes you've made. After this you can push the file to github.
```bash
git init
git add .
git commit -m "This field contains a string about changes you've made"
git status *optional
git push
```
# Week 2
## Feedback
![Screenflow](https://user-images.githubusercontent.com/55750126/75559702-331c7380-5a44-11ea-9f9b-9ac3c4eadafa.jpg)
In this image you can see the happy flow of my feature. At first I made every screen in a seperate html page, but if I want it to slide, I need to put everything in one html page and use translateX.
![html](https://user-images.githubusercontent.com/55750126/75671144-5f233900-5c7e-11ea-8a53-13c6e5cb34a9.jpg)
After I coded everything into one html page, I found another problem. If the styling doesn't load, the user has a button called next step, even though there is no next step button needed (since the whole form is on one page). This can't be fixed with one empty button, because it shows empty in html. The best option is to use a empty div, and style it with css to a button. I chose this option because we need to focus on progressive enhancement. I do not know if I would use this method in another project, since a div has no semantic value.

**Student-assistent**

I thought it would be a fun idea to use a slider as an input for the user to select their age. This was a bad idea, since you cant see the value you choose if you only have html. This is some feedback I got after showing my design to a student-assistent. He suggested me to use input[type="number"] instead. This might be harder to style, but it is a better option looking at user experience.

## Desk research on Linters
A linter is a program that checks if you've written correct code. Some linters are configurable, which means you can choose what 'rules' it has.  People use a linter to validate their code, but it can also be used in a team. This way you make sure everyone uses the same rules and styles.

> lint, or a linter, is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. _Wikipedia_

For example, you can install ESlint by typing npm install -g ESlint in your terminal. After you've done that, go to VScode and hold crtl + shift + p. Then choose create configuration. It will ask you a few questions and create a file called eslintrc.js.
```css
module.exports = {
    "env": {
        "browser": true,
        "commonjs": true,
        "es6": true,
        "node": true
    },
    "extends": "eslint:recommended",
    "parserOptions": {
        "ecmaVersion": 2018,
        "sourceType": "module"
    },
    "rules": {
        "indent": [
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "always"
        ]
    }
};
```
# Week 3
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

## Preparations for feedback session
**Planning**

Currently im focusing on frontend development, trying to get the static website completed. I'm still missing my javascript, but the html and css are complete and symantic correct. I'm spending quite some time on school, because I really like how Github works. I also think that these courses are extra important since i'm going on a short internship.

**Job story**

My jobstory is good. I chose this one because i'm very interested in the proces of registering. I want to know how it works. My job story suits all the requirements of the courses.
 
**Research & design**

My wiki shows quite a lot already, but I think I can improve on research aspects. It takes me a lot of time to learn and create. That's why I find it hard to documentate everything, because that takes even more time.

**Static website**

My static website is good, but can improve on responsiveness on Ipads. I also didn't add Javascript yet. I really should write something in the readme file, but I dont really know the difference between the wiki and the readmefile.

## Feedback from fellow students
**Tops**

- Leuke tone of voice
- Je website versie is echt profi
- Nice dat je al comments hebt toegevoegd bij css

**Tips**

- Wiki kan beter geordent worden
- Styling is een beetje saai
- Je div's kunnen vaak sections zijn
- Tablet size is nog een beetje gek dus ik zou nog even naar die mediaquery kijken
- Ik zou nooit een .container gebruiken want dat is niets-zeggend (Want als iemand anders je code moet overnemen is dat confusing)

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

# Week 4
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

## Requirement list
**When I'm looking for someone to date, I want to create a profile, so people will know who I am and what my interests are.**

For the requirement list, I will make use of the MoSCoW-method (Must have, Should have, Could have, and Won't have).
The app...
* Must have a way to register and create a account.
* Should have a way to login and remember who you are if you've recently logged in.
* Could have an option to select things you like and don't like.
* Won't have a way to filter other users.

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
# Week 5
## Github flow
**Creating branches**

When you create a branch in your project, you're creating an environment where you can do whatever you want. And it won't affect the master branch! This is handy because you can create branches to fix things or add things wihtout having to worry about breaking the master. It's a good practise to give your branches logic names like adding-likes or fixing-remember-password.

**Adding commits**

When you've created a branch it's time to add your code. Everytime you add, delete or edit a file you are making a commit, which means you should add a message. In this message you explain the changes you've made. This way you can go back in commit history to see where something was added and when something went wrong. It's also handy for other programmers to see what you've done and why.
**Opening pull request**

When you're opening up a pull request, people can look at your code to understand the general idea or help you with any errors. You can also ask for feedback.

**Merge**

Now that you've writen perfect code that has been checked it's time to add it to the masterbranch.
## How to Write a Git Commit Message
**Seven rules**
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

It is a good idea to type the most important changes in one sentence above and put details beneath it.
Don't write too much text, rather make more commits to your project
Make the first letter of the message capitalized
Don't end the message with a dot. You only have 50 characters!
Write the message as if you're giving command. Only the neccesary

## Be social guide
You can follow your friends on Github to check on their project and see what they are up to. This is a great way to learn new things from people. If you click on the watch button on the page you will get a notification when the repository gets updated.
You can also add a project of your friend to your star-list. This way you can easily acces this project. 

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
