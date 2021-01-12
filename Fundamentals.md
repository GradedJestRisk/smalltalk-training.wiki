# Object 

## Glossary 

Object
* object: private memory (state) + set of operations
* (instance) variable: a part of an object private memory
* method: a description on how to perform an object operation

Communication
* message: request to an object to carry an operation (operation name + arguments ? - invoke)
* interface: list of messages to which an object can respond
* receiver: object receiving the message (is the other the sender, then ?)

Grouping
* class: description of a group of similar objects
* instance: one of the objects described by a class - there's no object that is not described by a class, so (class) instance and object are same ?

System:
* primitive method: an operation performed by Smalltalk Virtual Machine
* system classes: the set of classes coming with Smalltalk system

# Expression 

## General 

Sequence of character that described an object, named the value of the expression, which is evaluated

4 types (their values):
* literals (expression) : a constant object, eg. 2, foo
* variable name (expression) : its value is the referenced variable value, eg. myVariable
* message (expression): determined by the method invoked
* block (expression): representing deferred activities

## Literals 
Literal:
* number: 1
* (individual) character: '1'
* strings of (characters): 'one'
* symbols: #foo (?)
* array: 
  * data structure, whose content is accessed by an integer index (one-based)
  * respond to messages, requesting access 
  * literal representation: sequence of literals (separated by space) `#(1 2 3)`
  * can mix types, and nest: `#((1 2 3) ('one' 2 ) 0 -1 )`

## variable 

Identifier:
* a letter
* (a sequence of letter or character) camelCase

Accessibility:
* private: single object, eg instance variable - start with lowercase 
* shared: between objects (same class ?)- start with uppercase

Assignment:
* change the object referred to by a variable
* any an expression become an assignment by including the prefix (:= or left arrow)
* type:
  * literal expression as in `quantity := 19` means 'a literal expression that make the variable (named) quantity to refer to the (literal constant)  number 19'
  * variable (name) expression as in `quantity := initialQuantity`
* can be nested as in `quantity := initialQuantity := 1 `</code>`

Pseudo-variable name: 
* identifier that refers to a special object
* its value cannot be changed (may be constant or not)
* constant
  * `true false`
  * `nil` for non-appropriate objects (eg. when a variable is not initialized)
* non-constant (depend on context)
  * self
  * super 

## Messages 

## Blocks
