# Introduction
Code conventions are important to programmers for many reasons:
* Eighty percent of the costs during the lifetime of the software is spent maintenance.
* Hardly a software is maintained by a single person.
* Code Conventions allow greater readability of the software source code, making the understanding of the faster and better engineers.

For the Convention to work all the people involved with the project should
stick to the conventions proposals.

***
# Document Organization
This document contains rules and good programming practices in different types of source files, to the extent that Ruby On Rails makes use of a wide range of languages. To better keep the structure of the document more organized and simple as possible, in order to facilitate consultation, organized the contents as follows: the first part refers to the Ruby source files, the second part of said rules for files Rails source, while the third part concerns the HTML source files and, finally, the fourth part refers to CSS source files. At the end of the document follows a table containing the naming conventions.

***
# PART ONE: RUBY SOURCE FILES
## Indetation
### Line Length
Lines should not exceed **80 characters**, as above that the lines go untreated for many terminals and tools.

### Indentation Size
The indentation must consist of only **2 spaces**. Do not use TABS rather than spaces.

### Wrapping Lines
When an expression does not fit on a single line should break it, according with the following general principles:
* Break after some point.
* Break after the operator.

### Chaining Multilines
When a method call extends above the limit of characters in a line it is necessary to break the call over a line. Use the option of breaking proposal below.

```ruby
array.size.magnitude
  .zero?
```

### Parameters of alignment in the Method Definition
When you define a method the parameter list may exceed the limit of characters in a line. If so, follow the example below for how to do.

```ruby
def clear_stack( argument_1, argument_2, argument_3 )
  # WRITE INSTRUCTIONS HERE.
end
```

### Parameters of alignment in the Method Call
It should align the parameters of a method call where they spread more than one line.
For this, use the example below:

```ruby
clear_stack( argument_1,
             argument_2,
             argument_3,
             argument_4 )
```

### Array Element Alignment
For when using Array literals use the following rule

```ruby
array = [
  'spam', 'spam', 'spam', 'spam', 'spam',
  'spam', 'spam', 'spam', 'spam', 'spam'
]
```

The same rule applies when a numeric array exceeds the character limit of a line.

## Comments
### Implementation Comments
Implementation comments should be used to give details about a given row or block of statements that are more easily on the understanding that particular part of the implementation. It is important to note that implementation comments should not explain what is happening in that code snippet, as this should already be done by the practice of self-explanatory code. Implementation comments are used as the sole means of detailing pass them is by words, as the unit of measurement of an item of data, or the reason for the implementation to be one way and not another.

All comments must start with a capital letter and end with a period.

#### Comments on Block
Block comments are used when it is not possible to say what is necessary on a single line. Are used to provide descriptions of data structures and algorithms.

* Block comments may be used within methods.
* Block comments within a method should be indented to the same level as the code that they describe.
* Subsequent to the first lines should be indented three spaces after the '#' symbol.

Example below show a implementation block comment.

```ruby
# This is a block comment. It server many purporses, including the description of an implemntation
#   detail that requires an explanation or something equally relevant.
#
```

#### Keywords Block Comments
Some Block comments are quite common, because they have a specific goal. To make it clear this objective is used a keyword to get attention. The keywords are accepted:

Keyword | Description
--------|-------
TODO    | To annotate a feature should be added later.
FIXME   | To annotate a specific breach of the code that should be fixed.
OPTIMIZE| To jot down a code of inefficiency or slowness that can cause performance problems.
HACK    | To observe a code snippet is questionable and should probably be rewritten.
REVIEW  | To annotate a point, a question to be discussed afternoon with the staff about the code.

The keywords should be used as follows:

```ruby
# TODO:
#   One method to do the search within the hash key corresponding to the element.
#

# FIXME:
#   The array is coming to that empty spot.
#
```

#### Line Comments
Short comments can appear on a single line indented to the level of the following code. If a comment can not be written in a single line, it should follow the block comment format.

A comment from a single line must be preceded by a blank line.

Below is a sample implementation of a single line comment.

```ruby
# This is a line comment.
```

#### Comment End of Line
Should be used for short comments on details in a row, as comment the unit of measurement of a given variable.

Follows a example:

```ruby
distance = 100 # In meters.
```

### Documentation Comments
Ruby has natively RDoc, a tool that generates documentation from the source code through the comments written on it, just as the JavaDoc. For a single code format type to be used following the instructions for the formatting and use of RDoc.

### Comments Commons (Tags)
Some comments are quite common during encoding and therefore will be treated as markup.

The following table sets forth the comments considered as markings:

Tags              | Description
------------------|------
NOTHING TO DO     | Should be used when the scope of an instruction does not have any effect. Typically used when a default statement, as else, has no effect.
EMPTY CONSTRUCTOR | Used to alert the constructor is empty and must remain empty.

```ruby
if distance > 99
  # WRITE INSTRUCTIONS HERE.

else
  # NOTHING TO DO.
```

## Statements
### A Statement by Line
Only a variable declaration is allowed per line.

```ruby
year = 2010
month = 3
day = 27
```

### Initialization
All variables must be initialized when they are declared.

### Declaration of Classes
In the class declaration follow the simple guidelines below:
* Avoid using class variables (using `@@` in the declaration of variables). This leads to bad behavior in the class hierarchy.
* Indenting methods `public`, `protected` and `private` as well as the definitions of these methods, as in the example below.

```ruby
def start_stack()
  # WRITE INSTRUCTIONS HERE.
end

def clear_stack( argument_1 )
  # WRITE INSTRUCTIONS HERE.
end

private

def add_element( argument_1 )
  # WRITE INSTRUCTIONS HERE.
end
```

* In the statement of singleton methods use the self.some_method format. This makes the toughest method refactorings. As in the example below:

```ruby
def self.clear_stack( argument_1 )
  # WRITE INSTRUCTIONS HERE.
end
```

### Declaration of Methods
In the declaration of methods follow basic instructions below:
* Do not use parentheses to show an empty parameter list.
* If there are parameters to be passed to the method highlights the list using parentheses. Keep no blank spaces to the parameter list and the name
method.
* The methods must be separated by a blank line.
* Do not use the word return to show the output of the method.

## Instructions and Structures
### Simple instructions
Each line should contain at most one statement.

### Compound Instructions
Compound instructions are statements that contains a list of instructions. These must be contained in a block `def - end`, properly indented, with an indentation retreat into the block.

### Return Instructions
The return of a method should always be a variable, except that there is a good reason to the contrary.

### Structure If and Else
Statements `If - Else` must meet the following formats:

```ruby
if variable > 100
  # WRITE INSTRUCTIONS HERE.
else
  # NOTHING TO DO
end
```

It should be remembered that an instruction If using the default behavior, Else, is required.

### Structure For and Each
One should avoid using `For` structures. Instead, use the `Each` method. For The structure is allowed when it is known what really should be done or when there is no use `Each` method.