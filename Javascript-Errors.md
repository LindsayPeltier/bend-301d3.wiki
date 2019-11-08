Coders write code, right? Yes, but we spend just as much time (if not more) debugging code. It's one of those universal coding truths, and the sooner you accept it, the sooner you can learn how to properly read and react to errors.

Here's a line-up of common error types:

* Reference Error - The code is looking for a variable, but oops, you haven't defined it yet. Or perhaps it's out of scope- which can happen if you neglect the nuances of let, const, and var. It's also possible that it's out of place, resulting in a hoisting issue. 

* Syntax Error - There is an order and specificity to javascript, and whenever these rules are violated it will affect your code. When a syntax error occurs in JavaScript, only the code contained within the same thread as the syntax error is affected and the rest of the code in other threads gets executed assuming nothing in them depends on the code containing the error [source](https://www.tutorialspoint.com/javascript/javascript_error_handling.htm). Syntax errors can be as simple as a missed operator or semicolon. Linters are invaluable in catching syntax errors as you code, but many can still slip through the cracks.  

* Range Error - These typically happen when anything that has a numeric value is not in it's legal range. For example, an array cannot be of negative length. 

* Type Error - If the variable type is not what the code is expecting, you will get a type error. You will also get a type error if you read a property or call a method on a null or undefined object. 

If you ever feel as though you are more of a debugger than a coder, then you're doing it right! And you're not alone. This [article](https://rollbar.com/blog/top-10-javascript-errors/)breaks down the most common javascript errors found after analyzing 1000 projects.  

