function add(a, b, c)
{
    console.log(a+b+c);
}

add(2, 2, 2);

function addmultiply(d, e, f)
{
    console.log(d+e*f);
}

addmultiply(3, 2, 2);

function checkFruit(fruit1, fruit2)
{
    if (fruit1 === 'banana')
    {
        console.log(fruit1);
    }
    else
    {
        console.log(fruit2);
    }
}

checkFruit('banana', 'apple');

function sayHello(name)
{
    console.log(`Hello from ${name}`);
}

sayHello("Node.js");

//Write a function called welcomeUser that takes one parameter 
//name and prints: Welcome, <name>! Call it with at least two different names.

function welcomeUser(name)
{
    console.log(`Welcome, ${name}!`)
}

welcomeUser("Will");
welcomeUser("Amelia"); 

//Task 3 – Multiple Parameters 
//Make a function called subtract(a, b) that 
//prints the result of a - b. Call it with subtract(10, 3).

function subtract(a, b)
{
    const result = a - b;
    console.log(`The result of ${a}-${b} equals ${result} `)
}

subtract(10, 3);

//Write a function called square(number) that returns the number 
//multiplied by itself.Save the result in a variable and console.log it.

function square(number)
{
    result = number * number;
    console.log(`The number ${number} multiplied by itself is equal to ${result}`)
}

square(4); 

//Create a function called profile(name, age, likesCoding) that returns a sentence like: 
//"Hi, I’m Sam, I am 25 years old, and it is true that I like coding." Test it with your own details.

function profile(name, age, likesCoding)
{
    console.log(`Hi, I'm ${name}, I am ${age} years old, and it is ${likesCoding} that I like coding.`)
}

profile("Ellie", 39, true);

//Make a function called greetWithTime(name, timeOfDay = "morning")
//that returns: "Good <timeOfDay>, <name>!" Call it once with both parameters, and once with only name.

function greetWithTime(name, timeOfDay = "morning")
{
    return `Good ${timeOfDay}, ${name}!`;
}

console.log (greetWithTime("Everyone"));

//Create a function called calculator(a, b, operator) that returns the result of: 
//- a + b if operator is "add" 
//- a - b if operator is "subtract" 
//- a * b if operator is "multiply" 
//- a / b if operator is "divide" 
//Test it with all four operators.

function calculator(a, b, operator) {
  switch (operator) {
    case "add":
      return a + b;
    case "subtract":
      return a - b;
    case "multiply":
      return a * b;
    case "divide":
      if (b === 0) {
        return "Error: Cannot divide by zero.";
      }
      return a / b;
    default:
      return "Error: Invalid operator. Please use 'add', 'subtract', 'multiply', or 'divide'.";
  }
}

console.log(`1 + 5 = ${calculator(1, 5, "add")}`);
console.log(`1 - 5 = ${calculator(1, 5, "subtract")}`); 
console.log(`1 * 5 = ${calculator(1, 5, "multiply")}`); 
console.log(`1 / 5 = ${calculator(1, 5, "divide")}`); 
// Testing division by zero
console.log(`1 / 0 = ${calculator(1, 0, "divide")}`); 
// Testing an invalid operator
console.log(`1 power 5 = ${calculator(1, 5, "power")}`); 

//Rewrite the square function as an arrow function.
const square = (number) => number * number;

const result = square(4);
console.log(`The number multiplied by itself is equal to ${result}`);

//Write a function called isAdult(age)
//that returns true if age ≥ 18, otherwise false.
//Then use it inside your profile function to say whether the person is an adult or not.

function isAdult(age)
{
    return age >= 18;
}

function profile(name, age, likesCoding = true)
{
    console.log(`Hi, I'm ${name}, It is ${isAdult(age) ? 'true that I am' : 'false that I am above 18, I am:'} ${age}, and it is ${likesCoding} that I like coding.`)
}

profile("Ellie", 9);

