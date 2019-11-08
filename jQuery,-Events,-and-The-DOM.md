# "Write less, do more."

Anything jQuery can do, you can always do with javascript. But jQuery does it better- and faster. 

With jQuery we can easily find and manipulate elements by creating jQuery objects and applying a method. The syntax is: $('object').method('parameter');.

**Cross-browser Compatibility**
With jQuery you do not need to incorporate code for multiple browsers. Feature detection puts the browser in charge of employing the best way to achieve a task from a list of options. 

**jQuery Scripts**
There is some strategy to where you place the jQuery scripts in your code. jQuery is best placed before the closing </body> tag where it will not block other things from downloading and can fully access the HTML which has had time to load into the DOM tree. 

You may come across code with jQuery scripts located in the </head> tag and also within the </body> - and there may be valid reasons - but these are not best practices and you should avoid incorporating this into your own code. 

**Looping and Chaining**
Looping and Chaining are great examples of how jQuery lets you "write less and do more". With looping you can update multiple elements with the same method. Chaining allows you to apply multiple methods to one element. Less code- more results.  


