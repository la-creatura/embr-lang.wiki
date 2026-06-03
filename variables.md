## variables
variables are things which can store values and be used in expressions. here's how you use them in expressions:
```
my_variable / 123 + 123
```
## variable assignment
to create a variable, you use an assignment operator after an identifier, and then the value you want the variable to have, like this:
```
myvariablename = 123
```
you can also use expressions
```
myvariable = 123 * 123 + 123
```
by default they are created in the global scope, meaning they can be accessed everywhere. using the $${\color{red}local}$$ keyword in a variable assignment will create them in the current scope and allow them to disappear with the scope, as global variables persist. here's how you create a local variable:
```
local myvar = 123
```
the same syntax is used for setting a variable's value after creating it, but the $${\color{red}local}$$ keyword will be ignored.
## example usage
```
import "embrlib"  # built-in plugin with input() function

user_input = ""  # create user_input

print("embr repl")

while user_input != "q"  # run this while user_input is not "q"
  user_input = input(">>>")  # set user_input to the user's console input
  if user_input == "hi"  # greet user if they entered "hi"
    print("hewwo")
  end
end
```