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
* can be nested as in `quantity := initialQuantity := 1 `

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

### Types

Message expression (eg. `people at:3 put:6`) contains:
  * a receiver - an object (eg. `people`)
  * a selector (eg. `at:put:`), which contains 
    * some keywords (eg. `at:` at `put:`)
    * a keyword is an identifier (eg. `at`) with a trailing colon (eg. `at:`)
  * some arguments (eg. `3` and `6`)
    
To sum up, a message (eg. `people at:3 put:6`) 
  * with 2 arguments (eg. `3` and `6`)
  * will have a selector with two keywords (eg. `at:put:`),

Message expression types:
  * unary: no argument, one object involved, the receiver 
    * `sin` in `theta sin`
    * `size` in `items size` 
  * binary: selector is non-alphanumeric character
    * `+` in `3 + 4` 
    * `<=` in  `total <= max`
  * keyword  
    * first keyword: `at`, its argument `3`
    * second keyword: `put`, its argument is `6`

### Two-way communication

Selector and arguments transmit information to the receiver about what type of response to make.
The receiver transmits information to the sender by returning an object that becomes the value of
the message expression.

If the message expression includes an assignment prefix (eg. `sum := 3 + 4`), 
the return value is assigned to the variable.

### Parsing
As an argument can be a message expression, we need to know the evaluation sequence.

Priority (highest first):
  * type (unary up to keyword)
  * order (left to right)

Details:
  * unary: left to right `-1.5 abs round` will evaluate to `1.5 round`
  * binary: left to right
    * overriding mathematical precedence ` 1 + 2 * 4` will evaluate to `3 * 4`, not `1 + 8`
    * but can be overriden with putting right in parentheses ` 1 + ( 2 * 4)`
  * unary and binary: unary first
    * `frame width + border width * 2` 
      * will be evaluated as `((frame width) + (border width)) * 2`
      * `frame width` and `border width` are unary      
      * `(..) + (..)` and ` (..) * 2 ` are binary, the one on the left is evaluated first 
    * but can be overriden with putting binary in parentheses
      * `frame width + border (width * 2)`
      * `frame width` unary will be evaluated first
      * then `width * 2` unary message
      * then `border ()` unary message
      * ending with binary `+`
  * unary, binary, keyword: 
    * first unary, then binary, then keyword
  
### Cascading
You can take advantage of the return value to send more message

````smalltalk
numbers := OrderedCollection new
numbers add: 1
numbers add: 2
numbers add: 3
````
Can be shortened to

````smalltalk
numbers := (OrderedCollection new add: 1, add: 2, add: 3)
````

# Blocks

## Basics
List:
  * implements control structures
  * represents a *dererred* sequence of actions
  * build of `[index := index +1. array at:index put: 0]`
    * sequence of expressions `index := index +1` and `array at:index put: 0`
    * separated by periods ` (..) . (..)`
    * delimited by square brackets `[ (..) . (..) ]`
  * can be assigned to a variable
  * is actually executed by sending the unary message `value`
  * eg. `increment := [ index + 1 ]` then `incrementBlock value`
  * a block return the value of the last expression
    *  eg. `nextIndex := increment value` will assign `index + 1` to `nextIndex`
    * `[] value` expression returns `nil`

## Control structure

### Conditional selection

Steps:
* create a expression evaluating to a boolean (the condition)
* send a message to this object, with selector and two blocks in argument
* `true` object will send a `value` message to one of the block in argument

Selectors:
 * `ifTrue:ifFalse`
 * `ifTrue`
 * `ifFalse`

````smalltalk
(number \\ 2) = 0
  ifTrue:  [parity := 1]
  ifFalse: [parity := 0]
````

Can be shortened to
````smalltalk
parity := (number \\ 2) = 0 ifTrue: [0] ifFalse: [1]
````

### Conditional repetition

Steps:
* create a block object evaluating to a boolean (the condition)
* send a message to this block object, with `whileTrue` selector and a block in argument
* the condition block will end a `value` message to itself
* if returned value is `true`, it will send a `value` message to the other block

Eg., to initialize an array
````smalltalk
index := 1.
[ index <= list size ]
  whileTrue:  [list 
                 at: index 
                 put: 0. 
               index := index + 1 ]
````
