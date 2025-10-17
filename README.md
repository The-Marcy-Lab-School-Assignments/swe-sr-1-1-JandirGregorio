# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

- A technical definition ("According to MDN, a function is...").
- An explanation of the concept with an analogy ("You can think of a function a ...")
- An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
- An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, **Functions are one of the fundamental building blocks in JavaScript. A function in JavaScript is similar to a procedure—a set of statements that performs a task or calculates a value, but for a procedure to qualify as a function, it should take some input and return an output where there is some obvious relationship between the input and the output. To use a function, you must define it somewhere in the scope from which you wish to call it.**

In other words, you think of a functions as set of instructions that can do specific or repetitive tasks for you. For example, when you do laundry, you follow a certain procedure, you organize your clothes, put them in the washing machine, add detergent and softener, close the lid, and the machine starts spinning. Once it the machine is done, it'll give back clean, washed clothes.

Let's emulate what I washing machine does using a function in the following example:

```js
/*
- Imagine this is an automated washing machine, and it returns a message depending of whether or not
  you put clothes in.
- hasClothes is a boolean (a true or false value)
- If hasClothes is true, it means we have clothes to wash
- Otherwise, a message will appear saying that nothing was washed.
*/
const washingMachine = (hasClothes) => {
  // if we have clothes in, we return a message
  if (hasClothes === true) {
    return "Beep beep... starting cycle...\nCycle is done. Clothes are washed!";
  }
  // If no clothes were given, we return a message indicating that
  return "Nothing was washed!";
};

console.log(washingMachine(true));
/*
        Output:
        Beep Beep starting cycle...
        Cyle is done. Clothes are washed!
 */
console.log(washingMachine(false));
// Outpus: Nothing was washed!
```

In the example above, we declare a functionin **Javascript** using an **arrow function**. The function begins with a curly bracket after the arrow `=> {`, and ends with a closing curlyvbracket at the very end `}`. This function represents a washing machine.

The function (or "machine") takes a parameter. In this case, a value `true` or `false`. Inside the functions there is a **code block** `{...}` that represents what the machine does. Think of it as what goes behind the scenes when you close the lid of your washing machine.

If the machine detects that there are clothes inside, it starts the cycle and **returns** a message saying that the clothes were washed. Otherwise, it **returns** a message saying nothing was washed.

Okay, we've built the washing machine and defined its functionality. Now, we have to **invoke** or **call** the function to use it.

To do so, we write `washingMachine(true)` or `washingMachine(false)`.
Using `console.log()` will print the message that was returned from the `washingMachine()` function.
