# New Learnings

- This will document all the things that I didn't know before but made my life easier.

## Sets

- A **Set** is a collection of unique values. It automatically prevents duplicate values from being stored.
- So lets say you want to filter an array for any duplicate values. Normally we would iterate over it using a _for_ loop or use the _.map_ object.

  ```JavaScript
   1| let arr1 = [4,5,2,6,7,2,5]
   2| let filteredArr = [];
   3|
   4| for(let i = 0; i < arr1.length; i++){
   5|   if(!(filteredArr.includes(arr1[i]))){
   6|     filteredArr.push(arr1[i])
   7|  }
   8|}
   9|
  10| console.log(filteredArr) // [4, 5, 2, 6, 7]

  ```

- Using _Set_ object, we can lessen the code we need to write.
  ```JavaScript
  1| let arr1 = [4,5,2,6,7,2,5]
  2| let filteredArr = new Set(arr1);
  3| // filteredArr is currently an object, so in order
  4| // to convert it, we need to use a spread operator
  5| // or use the Array.from() object method.
  6|
  7| console.log(Array.from(filteredArr))
  8| // [4, 5, 2, 6, 7]
  ```
- It can also be written like this. The _..._ is a spread operator.
  ```JavaScript
   1| let arr1 = [4,5,2,6,7,2,5]
   2| let filteredArr = [...new Set(arr1)];
   3| console.log(filteredArr)
   4| // [4, 5, 2, 6, 7]
  ```

### Set methods

- Below are the 4 methods you should learn.
  1. `.add(value)`
     - this will add a value to the Set if it is not already present. Adding 101 twice doesn't create a duplicate.

     ```JavaScript
         const ids = new Set();
         ids.add(101);
         ids.add(102);
         ids.add(101);

         console.log(ids); // Set {101, 102}
     ```

  2. `.has(value)`
     - checks whether a value exist. Returns `true` or `false`.This is useful when you need to check whether you've already encountered something.

     ```JavaScript
     const ids = new Set([101, 102, 103]);

     console.log(ids.has(102)); // true
     console.log(ids.has(999)); // false
     ```

  3. `.delete(value)`
     - removes a specific value. Returns `true` if the value was removed, otherwise `false`.

     ```JavaScript
     const ids = new Set([101, 102, 103]);

     ids.delete(102);

     console.log(ids); // Set {101, 103}
     ```

  4. `.clear()`
     - removes every value.

     ```JavaScript
     const ids = new Set([101, 102, 103]);

     ids.clear();

     console.log(ids.size); // 0
     ```

     - Note: **.size** to get the number of values in a Set. Unlike arrays, Sets don't use `.length`.

## Transpilers and Polyfills

- JavaScript is a language that keeps on changing ang improving. So it is not surprising that there will be new features coming out every now and then.
- But sometimes, these features might not be supported in some browsers and could take a while to be implemented. So how do we make sure that codes using the new features will be able to run on unsupported browser or environment,
- The solutions is to make use of the currently existing functionalities to imitate what the new features does.

### Transpilers

- _Transpiler_ is a piece of software that translates a code to another source code. It can parse ("read and understand") modern code and rewrite it using older syntax constructs, so that it can work on outdated engines.
- There used to be no _nullish coalescing operator_ on JavaScript. So older engines would not understand `height = height ?? 100`.
- A transpiler would analyze our code and rewrite `height ?? 100` into `(height !== undefined && height !== null) ? height : 100`.

  ```JavaScript
    // before running the transpiler
    height = height ?? 100;

    // after running the transpiler
    height = (height !== undefined && height !== null) ? height : 100;
  ```

### Polyfills

- A script that updates/adds new functions is called “polyfill”. It “fills in” the gap and adds missing implementations.
- For example, `Math.trunc(n)` is a function that “cuts off” the decimal part of a number, e.g `Math.trunc(1.23) `returns `1`.
- For this particular case, the polyfill for Math.trunc is a script that implements it, like this:
  ```JavaScript
    if (!Math.trunc) { // if no such function
      // implement it
      Math.trunc = function(number) {
        // Math.ceil and Math.floor exist even in ancient JavaScript engines
        return number < 0 ? Math.ceil(number) : Math.floor(number);
      };
    }
  ```
  [Source](https://javascript.info/polyfills)

## Mutability and Immutability

- In order to understand these, we need to know about `Primitives` and `Reference` data types. And also the difference between `reassignment` and `mutation`
- `Primitives` are data types that is _immutable_. Meaning that we cannot change the _value_ once it is declared.
- `Reference` are data types that are _mutable_. Meaning that we can change the value once it is declared.
- Look at the example below:

  ```JavaScript
  let a = 30;
  a = 31; //This is reassignment.

  console.log(a) // 31
  ```

- Look at variable `a`, it is holding the value `30`. Then we reassign the value of `a` to `31`. We did not _mutate_ the value of variable `a`, we reassigned it.
  - Even if we add a value to variable `a`, like this, `a = a + 1` would be considered still as _reassignment_.

  ```JavaScript
  let a = 30;
  a = a + 1; //This is still reassignment

  console.log(a) // 31
  ```

- So think of mutability like a box with a label. The label is the _variable_. Whats inside the box is the _value_. So when we reassign a variable, we are actually removing the the label of the box, and sticking it to a box that hold the new value. The box still exist with the old value, it just does not have any label. This is reassignment.

### Mutating Array Methods

- push()
- pop()
- unshift()
- shift()
- splice()
- sort()
- reverse()
- fill()
- copyWithin()

Note:
A method can be non-mutating while its callback

### NOTES:

- `Stack` and `Heap` does not determine `mutability`.
- `Reassignment` is not the same as `mutability`.
- `Non-mutating` means it does **NOT** modify the original _value_ or _object_. It also does not necessarily mean creating a new copy. Because when we talked about _non-mutating methods_, that method might retun other values such as `strings`, `number`, `boolean` etc.
- `Non-mutating methods`: These are _methods_ that is _non-mutating_. Meaning it does not modify the original data when you apply that method to a data type. All _non-mutating methods_ returns a value without modifying the original data. But the returned valued may be:
  - A _new_ `array` (slice(), filter())
  - A _new_ `string` (toUpperCase(), trim())
  - A `boolean` (includes(), startsWith())
  - A `number` (indexOf())
  - `undefined` (forEach())
  - The important distinction is:
    - Mutation: Does the operation modify the original data?
    - Return value: What does the operation give back?
- `Mutating` means it modifies the original _value_ or _object_.
- `Mutating methods` - These are _methods_ that **does** modify the original data. Some methods returns a value and some methods returns `undefined` like `forEach()`.
- `Summary` A method can be _non-mutating_ and _mutating_. They can also return a value or return `undefined`.
- `Mutability` describes whether the original gets changed, **NOT** whether memory gets allocated.
- `Reassignment`: Changing what a `variable` holds.

---

### AI NOTES

## Mutability and Immutability

- To understand these, you need `Primitives` vs `Reference` data types — and
  above all, the difference between **reassignment** and **mutation**. These are
  TWO DIFFERENT OPERATIONS, and confusing them is the main source of confusion.
  - 🔄 **Reassignment** — point a _variable_ at a different value.
    Available for every type. Never affects other variables.
  - ✏️ **Mutation** — change the _thing itself_, in place.
    Only possible on mutable types. Always affects every variable pointing at it.

- `Primitives` (number, string, boolean, null, undefined, symbol, bigint) are
  **immutable**: they have no parts you can reach into, so there is nothing to
  change. `5` is always `5`. The only thing you can do is reassign the variable
  to a _different_ value — which leaves the original value untouched.

## Using object functions(method)

- Though I know classes, never thought that I would be able to use objects this way. We can actually create an object to serve as the callback function that we will put inside the `.filter()` method.

  ```JavaScript
  let workReq = {
    hasVisa: true,
    hasSSS: true,
    minAge:18,
    maxAge: 35,
    canJoin(applicant) {
      return applicant.visa === this.hasVisa
        && applicant.sss === this.hasSSS
        && applicant.age >= this.minAge
        && applicant.age < this.maxAge
    }
  };

  let applicants = [
    { applicantNum: 1, visa: true, sss: true, age: 27 },
    { applicantNum: 2, visa: false, sss: true, age: 27 },
    { applicantNum: 3, visa: true, sss: false, age: 22 },
    { applicantNum: 4, visa: true, sss: true, age: 37 },
    { applicantNum: 5, visa: true, sss: true, age: 19 }
  ];

  let eligible = applicants.filter((applicant)=> workReq.canJoin(applicant));

  console.log(eligible);

  //[
  // { applicantNum: 1, visa: true, sss: true, age: 27 },
  // { appplicantNum: 5, visa: true, sss: true, age: 19 }
  //]
  ```

## Document Fragment

So apparently we can actually create a temporary container to append all of the created element before appending it to the parent.

```JavaScript
function appendNumOfDivs(num) {
  container.innerHTML = "";
  let gridCount = num * num;
  let fragment = document.createDocumentFragment();
  for (let i = 0; i < gridCount; i++) {
    fragment.appendChild(createSquareDivs());
  }
  container.appendChild(fragment);
}
```

This will lighten our process because we dont have to keep on rendering on the main container.

## Do not put any calculation inside a loop

So I had a problem that crashes my project wheneven I tried to render it. I am talking about this project: Etch-a-sketch.

The old code was:

```JavaScript
function calcContainerWidthHeight(num) {
  container.querySelectorAll(".square").forEach((item) => {
    item.style.height = container.clientHeight / num + "px";
    item.style.width = container.clientWidth / num + "px";
  });
}
```

The code about keeps on recalculating the height and width over and over again. Which causes the page to load and crash.

To solve the problem, we need to compute it once and then passed it to the divs.

```JavaScript
function calcContainerWidthHeight(num) {
  const h = container.clientHeight / num;
  const w = container.clientWidth / num;

  container.querySelectorAll(".square").forEach((item) => {
    item.style.height = h + "px";
    item.style.width = w + "px";
  });
}
```

## `document.documentElement` and `.className`

Apparently there is a method if we want to get the root element of an html. which is the `<html>` element itself.

We can use the `.documentElement` method.

```js
const root = document.documentElement;
console.log(root.className); // this will show the class attribue
```

Additionally, we can use `.className` method if we want to get the class name declared on any element.

```html
<div class="parent">
  Parent
  <div class="child-one child">One</div>
  <div class="child-two child">two</div>
  <div class="child-three child">three</div>
  <div class="child-four child">Font size</div>
</div>
```

```javascript
const root = document.documentElement;
const firstDiv = root.querySelector(".child-one");
console.log(firstDiv.className); // child-one child
```

We can use this knowledge if we want to toggle between themes.

```html
<div class="container">
  <p>
    You're now viewing this example with the
    <span class="theme-name">dark</span> theme!
  </p>
  <button class="theme-toggle">Toggle Theme</button>
</div>
```

```css
:root.dark {
  --border-btn: 1px solid rgb(220, 220, 220);
  --color-base-bg: rgb(18, 18, 18);
  --color-base-text: rgb(240, 240, 240);
  --color-btn-bg: rgb(36, 36, 36);
}
​ :root.light {
  --border-btn: 1px solid rgb(36, 36, 36);
  --color-base-bg: rgb(240, 240, 240);
  --color-base-text: rgb(18, 18, 18);
  --color-btn-bg: rgb(220, 220, 220);
}
​ body,
.theme-toggle {
  color: var(--color-base-text);
}
​ body {
  background-color: var(--color-base-bg);
  padding: 10px;
}
​ .container {
  display: flex;
  flex-direction: column;
  align-items: center;
}
​ p {
  font-size: 1.5rem;
}
​ .theme-toggle {
  background-color: var(--color-btn-bg);
  border: var(--border-btn);
  font-size: 1.125rem;
  padding: 10px 20px;
}
​ .theme-toggle:hover {
  cursor: pointer;
}
​ .theme-toggle:focus {
  outline: var(--border-btn);
}
```

```js
function setTheme() {
  const root = document.documentElement;
  const newTheme = root.className === "dark" ? "light" : "dark";
  root.className = newTheme;

  document.querySelector(".theme-name").textContent = newTheme;
}

document.querySelector(".theme-toggle").addEventListener("click", setTheme);
```

## `[[Prototype]]`

All objects in JavaScript cab be linked to another object which is called their prototype(also know as its <span style="color: oklch(52.5% 0.223 3.958)">[[Prototype]]</span>). If a property or method is not found on the object itself, JavaScript looks for it in the <span style="color: oklch(52.5% 0.223 3.958)">[[Prototype]]</span>.

```js
function Book(title, author, numOfPages, haveRead){
  this.title = title;
  this.author = author;
  this.numOfPages = numOfPages;
  this.haveRead = haveRead;
  this.info = function(){
    return `${this.title} by ${this.author}, ${numOfPages} pages, ${this.haveRead}`
  }
}

const hobbit = new Book("The Hobbit", "J.R.R Tolkien", "295","not read yet")

console.log(hobbit.info())

console.log(Book.prototype) // prints {}
console.log{Object.getPrototypeOf(hobbit)}// prints {}

Object.getPrototypeOf(hobbit) === Book.prototype; // returns true
```

### 1. All objects in JavaScript have a [[Prototype]]

- You can check the object’s `[[Prototype]]` by using the `Object.getPrototypeOf()` function on the object, like `Object.getPrototypeOf(hobbit)`.
- `Object.getPrototypeOf(hobbit)` will return the object at the `.prototype` property of the `Book` constructor (i.e. `Book.prototype`).

### 2. The [[Prototype]] is another object

- The value of the `Book.prototype` contains an object.
- A reference to `Book.prototype` is stored in every instance of a `Book` object as its [[Prototype]].
- Hence, `true` is returned when you get `Book1`’s `[[Prototype]]` and check for referential equality against the object at `Book.prototype`.

### 3. …that the original object inherits from, and has access to all of its [[Prototype]]’s methods and properties

-So, any properties or methods defined on `Book.prototype` will be available to the created Book objects!

```js
Book.prototype.readMe = function () {
  console.log("Hello, please take time to read me!");
};

hobbit.readMe(); // logs "Hello, please take time to read me!"
```

> 📝 `.__proto__`  
> In some docs or codebases, you may see `.__proto__` being used on an object to get or set its [[Prototype]] instead of using `Object.getPrototypeOf()` or `Object.setPrototypeOf()`. This is due to historical reasons; `.__proto__` is a non-standard and deprecated approach, so it is not recommended to use it to access an object’s [[Prototype]].

> 📝 Object.getPrototypeOf() vs .prototype
> A common cause of confusion comes from dealing with the .prototype property of constructor functions.
> `.prototype` is a property of functions that determines what a new object instance’s `[[Prototype]]` will be set to when the function is called with `new`. `.prototype` is not for accessing an object’s [[Prototype]] - that’s what Object.getPrototypeOf() is for.

![prototype](image.png)

### [Why do we need Prototypes](https://www.theodinproject.com/lessons/node-path-javascript-object-constructors#prototypal-inheritance)

1. **Save memory**: If each book gets its own `info` function, 1,000 books means 1,000 function objects. If `info` is on `Book.prototype`, there is one shared function that all the books can find through their prototype links.

2. **Reuse behavior**: Every book can call `info()` without having its own copy. JavaScript looks for `info` on the book first, then follows its prototype link to find it.

#### Notes

The Book is an object, so it also inherits from the `Object.prototype`. `Object.prototype` has many methods and functions. Some are below

- `.valueOf()`

  ```js
  console.log(hobbit.valueOf());

  Book {
    title: 'The Hobbit',
    author: 'J.R.R Tolkien',
    numOfPages: '295',
    haveRead: 'not read yet',
    info: [Function (anonymous)]
  }
  ```

- `.hasOwnProperty()`
  ```js
  hobbit.hasOwnProperty("valueOf"); // false
  Object.prototype.hasOwnProperty("valueOf"); // true
  ```
- `.getPrototypeOf("Book.prototype")`;

  ```js
  Object.getPrototypeOf(Book.prototype); // [object Object];
  ```

- `.setPrototypeOf()`

  ```js
  function Person(name) {
    this.name = name;
  }

  Person.prototype.sayName = function () {
    console.log(`Hello, I'm ${this.name}!`);
  };

  function Player(name, marker) {
    this.name = name;
    this.marker = marker;
  }

  Player.prototype.getMarker = function () {
    console.log(`My marker is "${this.marker}"`);
  };

  Object.getPrototypeOf(Player.prototype); // returns Object.prototype

  // Now make `Player` objects inherit from `Person`
  Object.setPrototypeOf(Player.prototype, Person.prototype);
  Object.getPrototypeOf(Player.prototype); // returns Person.prototype

  const player1 = new Player("steve", "X");
  const player2 = new Player("also steve", "O");

  player1.sayName(); // Hello, I'm steve!
  player2.sayName(); // Hello, I'm also steve!

  player1.getMarker(); // My marker is "X"
  player2.getMarker(); // My marker is "O"
  ```

  - From the code, we can see that we’ve defined a `Person` from whom a `Player` inherits properties and functions, and that the created `Player` objects are able to access both the `.sayName` and the `.getMarker` functions, in spite of them being defined on two separate `.prototype` objects! This is enabled by the use of the `Object.setPrototypeOf()` function. It takes two arguments - the first is the one which inherits and the second argument is the one which you want the first argument to inherit from. This ensures that the created `Player` objects are able to access the `.sayName` and `.getMarker` functions through their prototype chain.
  - Though it seems to be an easy way to set up Prototypal Inheritance using `Object.setPrototypeOf()`, the prototype chain has to be set up using this function before creating any objects. Using `setPrototypeOf()` after objects have already been created can result in performance issues.
