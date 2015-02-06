# The Idris interpreter
The interpreter is an interactive environment where you can compute values in Idris, and see the result, plus a lot more.  To start the interpreter, in the command line, run
```
$ idris
```
You should see something like
```
    ____    __     _                                          
    /  _/___/ /____(_)____                                     
    / // __  / ___/ / ___/     Version 0.9.15.1
  _/ // /_/ / /  / (__  )      http://www.idris-lang.org/      
 /___/\__,_/_/  /_/____/       Type :? for help               

Idris is free software with ABSOLUTELY NO WARRANTY.            
For details type :warranty.
Idris>
```
Now we're ready to try out Idris.  For future reference, to quit type ```:q``` then enter.
## Trying out the interpreter
Idris is a purely functional language, which means a lot of the focus is on computing expressions.  If you type an expression into the intepreter, Idris will try to evaluate it.  For example
```
Idris> "hello"
"hello" : String
```
evaluates ```"hello"``` to be itself.  When it shows you the evaluation, it also shows you the type.  The interpreter inferred the type ```String``` in this case.
Some more examples
```
Idris> 'a'
'a' : Char
Idris> 5
5 : Integer
```
These show some other primitive type of Idris, ```Char``` and ```Integer```.

If we try to make a list, like
```
Idris> [1,2,3]
Can't disambiguate name: Prelude.List.::, Prelude.Stream.::, Prelude.Vect.::
```
we get an error.  This is because there are a few types of list that Idris knows, and it doesn't know which one you wanted to make.  Next we'll move on to variables with explicit types, so that Idris won't have to guess what type we meant.  But we can't do that directly in the interpeter, so for now we can write something like
```
Idris> the (List Int) [1,2,3]
[1, 2, 3] : List Int
```
Don't worry too much about what ```the (List Int) [1,2,3]``` really means, for now it's just a way of telling the interpreter what type we want ```[1,2,3]``` to be.
## Functions
In order to do interesting things, we need to apply functions to values.  Idris has a number of useful function built in.  For example the ```show``` function converts a value to a ```String```
```
Idris> show 5
"5" : String
```
For functions of more than one variable, we just list the arguments after the function name, for example
```
Idris> strIndex "hello" 1
'e' : Char
```
The function ```strIndex``` takes two arguments, a string and an integer, and returns the character at the index specified.

When calling functions, it's important to get brackets right, e.g.
```
Idris> strIndex show 31415926535 5
(input):1:10:Can't convert
        a -> String
with
        String
Idris> strIndex (show 31415926535) 5
'9' : Char
```
In the first case, Idris thinks you are trying to call strIndex with four values, which is an error.  In the second case, the brackets show that you are calling ```strIndex``` with two arguments, ```show 31415926535``` and ```5```.

### A Note on Currying
Even though we talk about functions with multiple arguments, actually there is no such concept in Idris.  Functions with multiple arguments can be described as functions with one argument, by the procedure known as *currying*.  For example the function ```strIndex``` has type ```String -> Int -> Char```.  This is shorthand for ```String -> (Int -> Char)``` which means a function that takes a ```String``` and returns a function that takes and ```Int``` and returns a ```Char```.

## Operators
Operators are just functions that can have "infix" notation, that is, where the function has two arguments and the function name goes in the middle of the arguments, instead of coming first.  For example
```
Idris> "hello" ++ "world"
"helloworld" : String
```
# Working with Modules
In order to do more interesting things, we need to go beyond the intepreter.  To do this, we first write a module file and then run the interpreter with that module loaded.  Create a file called ```values.idr``` and add the following code
```idris
module values

x : Int
x = 42

foo : String
foo = "Sausage machine"

bar : Char
bar = 'Z'

quux : Bool
quux = False

items : List String
items = ["pen", "bike", "cat"]
```
The first line indicates that we are defining a module named ```values```, and the other lines define some Idris values.

