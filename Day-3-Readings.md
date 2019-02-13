# ## 12-Feb-18

* 2 types of Objects:
  * Literal - gives the ability to add one or more keys/values pairs
  
  * Constructed - have to add everything one by one
  * "[ ]" and ".b" syntax will still pull the location from the object
* Computed Property Names
  * specified by an expression, surrounded by a [ ] pair, in the key-name position of an object-literal declaration: (example from _You Don't Know JavaScript_)
           var myObject = {
	[prefix + "bar"]: "hello",
	[prefix + "baz"]: "world"
        };
* Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances. _3 Different Kinds of Prototypal Inheritance: ES6+ Edition_