JavaScript adds interactivity to web pages.
It runs in browsers and on servers.
It can change HTML, CSS, and handle user events.
console.log("Hello JavaScript");
console.log() prints information for developers.
alert() shows a browser popup.
document.write() writes into the page.
console.log("Debug message");
alert("Welcome!");
Statements usually end with semicolons.
Code runs from top to bottom.
Use curly braces for blocks.
JavaScript Study Notes
JavaScript Introduction
Core idea
Example
JavaScript Output
Core idea
Example
JavaScript Syntax
Core idea
let name = "Dinesh";
console.log(name);
let creates a changeable variable.
const creates a value that cannot be reassigned.
Avoid var in modern JavaScript.
let score = 10;
const name = "Arun";
score = 20;
Arithmetic operators perform calculations.
Comparison operators return true or false.
Logical operators combine conditions.
let total = 5 + 3;
let isAdult = age >= 18;
let canEnter = isAdult && hasTicket;
if runs code when a condition is true.
else if checks another condition.
else runs when no condition matches.
Example
JavaScript Variables
Core idea
Example
JavaScript Operators
Core idea
Example
JavaScript If Conditions
Core idea
if (score >= 90) {
console.log("Excellent");
} else if (score >= 50) {
console.log("Pass");
} else {
console.log("Fail");
}
Loops repeat code multiple times.
for is best for known repetition counts.
while repeats while a condition remains true.
for (let i = 1; i <= 5; i++) {
console.log(i);
}
Functions group reusable code.
Parameters accept input values.
return sends a result back.
function add(a, b) {
return a + b;
}
console.log(add(2, 3));
Example
JavaScript Loops
Core idea
Example
JavaScript Functions
Core idea
Example
JavaScript Timers
setTimeout runs code after a delay.
setInterval repeats code at intervals.
Use clearTimeout or clearInterval to stop them.
setTimeout(() => console.log("Delayed"), 1000);
Strings store text.
Use single quotes, double quotes, or template literals.
Template literals support variables with ${}.
const name = "Dinesh";
console.log(`Hello, ${name}`);
JavaScript uses one number type for integers and decimals.
Number() converts values to numbers.
parseInt() and parseFloat() parse strings.
const price = Number("199");
console.log(price + 1);
Core idea
Example
JavaScript Strings
Core idea
Example
JavaScript Numbers
Core idea
Example
JavaScript Objects
Objects store related data as key-value pairs.
Access values using dot or bracket notation.
Objects can contain functions called methods.
const student = {
name: "Arun",
marks: 90,
greet() {
return `Hi ${this.name}`;
}
};
Scope determines where variables are accessible.
Global scope is available throughout the script.
Block scope limits let and const to {}.
{
let secret = "hidden";
}
// secret is not available here
Date represents dates and times.
Create dates with new Date().
Use methods to get year, month, day, and time.
const today = new Date();
console.log(today.getFullYear());
Core idea
Example
JavaScript Scope
Core idea
Example
JavaScript Dates
Core idea
Example
Arrays store ordered values.
Index starts at 0.
Common methods: push, pop, map, filter, reduce.
const marks = [80, 90, 70];
const doubled = marks.map(m => m * 2);
Sets store unique values.
Duplicate values are ignored.
Useful for removing duplicates.
const unique = new Set([1, 2, 2, 3]);
Maps store key-value pairs.
Keys can be any data type.
Use set, get, has, and delete.
const scores = new Map();
scores.set("Arun", 90);
console.log(scores.get("Arun"));
JavaScript Arrays
Core idea
Example
JavaScript Sets
Core idea
Example
JavaScript Maps
Core idea
Example
for...of loops through iterable values.
for...in loops through object keys.
Array methods are often cleaner than manual loops.
for (const mark of marks) {
console.log(mark);
}
Math provides mathematical methods.
Math.round() rounds numbers.
Math.random() generates a random decimal.
console.log(Math.round(4.6));
console.log(Math.floor(Math.random() * 10));
Regular expressions match text patterns.
Create them with slashes or RegExp.
Useful for validation and searching.
const pattern = /hello/i;
console.log(pattern.test("Hello world"));
JavaScript Iterations
Core idea
Example
JavaScript Math
Core idea
Example
JavaScript RegExp
Core idea
Example
Primitive types: string, number, boolean, null, undefined, symbol, bigint.
Objects include arrays, functions, and dates.
typeof identifies a value type.
console.log(typeof "hi");
console.log(typeof 10);
console.log(typeof {});
Errors stop normal execution.
try contains risky code.
catch handles the error.
try {
JSON.parse("{invalid}");
} catch (error) {
console.log(error.message);
}
Use console.log() to inspect values.
Browser DevTools shows errors and network activity.
Breakpoints pause code for inspection.
console.log({ name, score });
JavaScript Data Types
Core idea
Example
JavaScript Errors
Core idea
Example
JavaScript Debugging
Core idea
Example
DOM represents the page as objects.
JavaScript can read and change HTML.
Use querySelector to select elements.
const heading = document.querySelector("h1");
heading.textContent = "Updated title";
Events respond to user actions.
Common events: click, input, submit, keydown.
Use addEventListener to attach handlers.
button.addEventListener("click", () => {
console.log("Button clicked");
});
Fetch requests data from a server.
It returns a Promise.
Use await or .then() to handle results.
const response = await fetch("/api/users");
const data = await response.json();
JavaScript DOM
Core idea
Example
JavaScript Events
Core idea
Example
JavaScript Fetch API
Core idea
Example
JSON is a text format for data exchange.
JSON.stringify() converts an object to JSON.
JSON.parse() converts JSON to an object.
const user = { name: "Arun" };
const json = JSON.stringify(user);
const obj = JSON.parse(json);
Asynchronous code does not block the main thread.
Promises represent future values.
async/await makes asynchronous code easier to read.
async function getUser() {
const response = await fetch("/api/user");
return response.json();
}
Classes create object blueprints.
constructor initializes properties.
Methods define object behavior.
class Student {
constructor(name) {
this.name = name;
}
greet() {
JavaScript JSON
Core idea
Example
JavaScript Asynchronous JavaScript
Core idea
Example
JavaScript Classes
Core idea
Example
return `Hi ${this.name}`;
}
}
Modules split code into reusable files.
export shares values.
import uses them in another file.
export function add(a, b) {
return a + b;
}
import { add } from "./math.js";
DOM navigation moves between related elements.
parentElement accesses the parent.
children accesses child elements.
const parent = item.parentElement;
const children = parent.children;
Web APIs provide browser capabilities.
Examples: localStorage, geolocation, fetch, timers.
They extend JavaScript beyond basic calculations.
JavaScript Modules
Core idea
Example
JavaScript DOM Navigation
Core idea
Example
JavaScript Web APIs
Core idea
localStorage.setItem("theme", "dark");
Example