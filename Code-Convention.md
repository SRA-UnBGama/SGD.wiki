#Summary
* [Introduction][introduction]
* [Document Organization][document organization]
* [Part One: Ruby Source Files][part one]
* 1. [Indentation][indentation]
* 2. [Comments][comments]
* 2.2 [Documentation Comments][documentation comments]
* 3. [Statements][statements]
* 4. [Instructions and Structures][instructions and structures]
* 5. [White Spaces][white spaces]
* [Part Three: HTML Source Files][part three]
* 1. [Tags and names][tags and names]
* 2. [Indentation and White Spaces][indentation and white spaces]
* 3. [Comments][comments]

***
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
## 1. Indentation
### 1.1 Line Length
Lines should not exceed **80 characters**, as above that the lines go untreated for many terminals and tools.

### 1.2 Indentation Size
The indentation must consist of only **2 spaces**. Do not use TABS rather than spaces.

### 1.3 Wrapping Lines
When an expression does not fit on a single line should break it, according with the following general principles:
* Break after some point.
* Break after the operator.

### 1.4 Chaining Multilines
When a method call extends above the limit of characters in a line it is necessary to break the call over a line. Use the option of breaking proposal below.

```ruby
array.size.magnitude
  .zero?
```

### 1.5 Parameters of alignment in the Method Definition
When you define a method the parameter list may exceed the limit of characters in a line. If so, follow the example below for how to do.

```ruby
def clear_stack( argument_1, argument_2, argument_3 )
  # WRITE INSTRUCTIONS HERE.
end
```

### 1.6 Parameters of alignment in the Method Call
It should align the parameters of a method call where they spread more than one line.
For this, use the example below:

```ruby
clear_stack( argument_1,
             argument_2,
             argument_3,
             argument_4 )
```

### 1.7 Array Element Alignment
For when using Array literals use the following rule

```ruby
array = [
  'spam', 'spam', 'spam', 'spam', 'spam',
  'spam', 'spam', 'spam', 'spam', 'spam'
]
```

The same rule applies when a numeric array exceeds the character limit of a line.

## 2. Comments
### 2.1 Implementation Comments
Implementation comments should be used to give details about a given row or block of statements that are more easily on the understanding that particular part of the implementation. It is important to note that implementation comments should not explain what is happening in that code snippet, as this should already be done by the practice of self-explanatory code. Implementation comments are used as the sole means of detailing pass them is by words, as the unit of measurement of an item of data, or the reason for the implementation to be one way and not another.

All comments must start with a capital letter and end with a period.

#### 2.1.1 Block Comments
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

#### 2.1.2 Keywords Block Comments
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

#### 2.1.3 Line Comments
Short comments can appear on a single line indented to the level of the following code. If a comment can not be written in a single line, it should follow the block comment format.

A comment from a single line must be preceded by a blank line.

Below is a sample implementation of a single line comment.

```ruby
# This is a line comment.
```

#### 2.1.4 Comment End of Line
Should be used for short comments on details in a row, as comment the unit of measurement of a given variable.

Follows a example:

```ruby
distance = 100 # In meters.
```

### 2.2 Documentation Comments
Ruby has natively RDoc, a tool that generates documentation from the source code through the comments written on it, just as the JavaDoc. For a single code format type to be used following the instructions for the formatting and use of RDoc.

#### 2.2.1 How to Use

To make use of RDoc is only necessary to make a comment above the class or method that you are documenting. Below is some markings that should be adopted as the standard for the formatting of the documentation comment.

At the end of every documentation comment use a blank line in comment format.

#### 2.2.2 Documentation Comment Standardization

All documentation comment should follow the below standard:

```ruby
# [brief comment about the purpose of the method, class, or constant].
#
# * *Params*
#   1. +first_param+: [brief description].
#   2. +second_param+:[brief description].
#   n. +nth+: [brief description].
#
# * *Return*:
#   - +return+: [brief descrition].
#
# * *Raises*:
#   1. +first_exception+: [brief description].
#   2. +second_exception+:[brief description].
#   n. +nth+: [brief description].
#
def method_name
end
```

#### 2.2.3 Titles
Titles can be written with `=` and can have various levels.

```ruby
# = Introduction
#
# Commander is a simple class that wraps some shell commands into a pretty DSL.
#
# = Basics
#
# Here's what you need to know before starting.
#
# == Installation
#
# To install Commander, just run "sudo gem install commander".
#
class Commander
end
```

#### 2.2.4 Text styles
The text can have several tags like bold, italics and code texts. Below is the dialing.

* To mark text as bold, use the dial with * TEXT * asterisks.
* To mark a text as italics, use the dial to underscore _TEXTO_.
* To mark a text as code, use the dial to underscore + TEXT +.

```ruby
# *Remember* to install the Commander library before trying to require
# it on your code.
#
class Commander
end

# To use Commander you have to _require_ the library first.
#
class Commander
end

# To install Commander, just run +sudo gem install commander+.
#
class Commander
end
```

#### 2.2.5 Lists
You can create ordered lists.

```ruby
# In order to use Commander you have to:
#
# 1. Install it
# 2. Require it on your code
# 3. Instantiate the Commander class
#
class Commander
end
```

You can also create unordered lists.

```ruby
# Commander's features:
#
# - List files and directories
# - Create directories
# - Copy files
#
class Commander
end
```

To create lists with labels, use the format label :: value. Remember to indent the values as shown.

```ruby
# = Commander
#
# Author:: Nando Vieira
# E-mail:: nando@simplesideias.com.br
# URL::    http://simplesideias.com.br
#
class Commander
end
```

#### 2.2.6 Hyperlinks
Class names, source files, method names or characters preceded by hash are automatically linked.

```ruby
# The Commander library has some nice methods like Commander#watch.
#
class Commander
  def watch
  end

  #See #watch
  #
  def spy
  end
end
```

Links starting with `http:`, `ftp:` `mailto:` `www` and are automatically recognized.

```ruby
# To know more about ActiveSupport, go to http://as.rubyonrails.com
#
class Commander
end
```

You can also define links using the label format [link], as in the example below.

```ruby
# See ActiveSupport[http://as.rubyonrails.com] documentation.
#
class Commander
end
```

#### 2.2.7 Separators
To separate text blocks, use three or more sequential hyphens.

```ruby
# This is the first part
#
# ---
#
# This is the second part
#
class Commander
end
```

#### 2.2.8 Code Blocks
To create blocks of code, Indent the code with two spaces from the beginning of the comment.

```ruby
# To install Commander, run:
#
#  sudo gem update --system
#  gem sources -a http://example.com/rubygems
#  sudo gem install commander
#
# Then you're good to go!
#
class Commander
end
```

#### 2.2.9 Sections
To create a section, you must use the format: section: TITLE.

```ruby
# :section: Introduction
# Lorem ipsum dolor sit amet, consectetur adipisicing elit,
# sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
# Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris
# nisi ut aliquip ex ea commodo consequat.
# :section: Install
# Duis aute irure dolor in reprehenderit in voluptate velit esse
# cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat
# cupidatat non proident, sunt in culpa qui officia deserunt mollit
# anim id est laborum.
#
```

#### 2.2.10 Internal Comments
Every time the RDoc is a comment like # -, following passage does not appear in the documentation. To make comments to be regenerated, use # ++ or add a line break.

```ruby
# The Commander class allows you to execute shell commands by using
# a pretty nice DSL.
#
#--
# HISTORY
# [2010-01-08] Created first release

#--
# TODO
# * increase performance
# * export gem
#++
class Commander
end
```

#### 2.2.11 Setting the Visibility
Often we want to generate documentation only what can be used, leaving aside classes that are only an abstraction layer, for example. To set this kind of visibility, use the: nodoc:.

```ruby
# All commands should inherited from AbstractCommand, implementing
# the AbstractCommand#run method.
class Commander::AbstractCommand # :nodoc:
  def run
    raise AbstractMethod
  end
end
```

Imagine you have a namespace with several modules that should not appear in the documentation. You can set the formatting: nodoc: for each of these modules, or you can hide all namespace modules with the: nodoc: all.

```ruby
module Command # :nodoc: all
  class AbstractMethod
    def run
    end
  end

  class AbstractOutput
    def display
    end
  end
end
```

### 2.3 Comments Commons (Tags)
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

## 3. Statements
### 3.1 A Statement by Line
Only a variable declaration is allowed per line.

```ruby
year = 2010
month = 3
day = 27
```

### 3.2 Initialization
All variables must be initialized when they are declared.

### 3.3 Declaration of Classes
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

### 3.4 Declaration of Methods
In the declaration of methods follow basic instructions below:
* Do not use parentheses to show an empty parameter list.
* If there are parameters to be passed to the method highlights the list using parentheses. Keep no blank spaces to the parameter list and the name
method.
* The methods must be separated by a blank line.
* Do not use the word return to show the output of the method.

## 4. Instructions and Structures
### 4.1 Simple instructions
Each line should contain at most one statement.

### 4.2 Compound Instructions
Compound instructions are statements that contains a list of instructions. These must be contained in a block `def - end`, properly indented, with an indentation retreat into the block.

### 4.3 Return Instructions
The return of a method should always be a variable, except that there is a good reason to the contrary.

### 4.4 If and Else Structure
Statements `If - Else` must meet the following formats:

```ruby
if variable > 100
  # WRITE INSTRUCTIONS HERE.
else
  # NOTHING TO DO
end
```

It should be remembered that an instruction If using the default behavior, Else, is required.

### 4.5 For and Each Structure
One should avoid using `For` structures. Instead, use the `Each` method. For The structure is allowed when it is known what really should be done or when there is no use `Each` method.

`For` statements must meet the following formats:

```ruby
for element in
  # WRITE INSTRUCTIONS HERE.
end
```

`Each` statements should follow the following format:

```ruby
array.each do | variable|
  # WRITE INSTRUCTIONS HERE.
end
```

### 4.6 While Structure
`While` statements must meet the following formats:

```ruby
while count < 100
  # WRITE INSTRUCTIONS HERE.
end
```

### 4.7 Until structure
`Until` statements must meet the following formats:

```ruby
until count < 100 do
  # WRITE INSTRUCTIONS HERE.
end
```

### 4.8 Case Structure
`Case` statements must meet the following formats:

```ruby
case song.name
when "Metal Contra as Nuvens"
  # WRITE INSTRUCTIONS HERE.
when "A Ordem dos Templários"
  # WRITE INSTRUCTIONS HERE.
when "A Montanha Mágica"
  # WRITE INSTRUCTIONS HERE.
else
  # WRITE INSTRUCTIONS HERE.
end
```

```ruby
kind = case year
       when 1850..1889 then "Blues"
       when 1890..1909 then "Ragtime"
       when 1910..1929 then "New Orleans Jazz"
       when 1930..1939 then "Swing"
       when 1940..1950 then "Bebop"
       else "Jazz"
       end
```

### 4.9 Begin - Rescue - Ensure Structure
`Begin` statements must meet the following formats:

```ruby
begin
  # WRITE INSTRUCTIONS HERE.
rescue OneTypeOfException
  # WRITE INSTRUCTIONS HERE.
rescue AnotherTypeOfException
  # WRITE INSTRUCTIONS HERE.
else
  # WRITE INSTRUCTIONS HERE.
  #   Other type of Exception.
  #
ensure
  # Always will be executed.
end
```

## 5. White Spaces
### 5.1 Blank Lines
Two blank lines should always be used in the following circumstances:
* Between sections of a file.
* Between class definitions and modules.

A blank line should always be used in the following circumstances:
* Among methods.
* Among Before a block comment or a comment of a single line.
* At the end of every file.
* To separate logical blocks within methods.

### 5.2 White Spaces
#### 5.2.1 In Statements
In any instruction that makes use of multiple fields separated by commas, put a blank space after the comma.

```ruby
def clear_stack( arg_1, arg_2, arg_3, )
  # WRITE INSTRUCTIONS HERE.
end
```

In any declaration of method or variable that makes use of parentheses, put a blank space separating the internal contents of the parentheses itself.

```ruby
def add_element( arg_1 )
  # WRITE INSTRUCTIONS HERE.
end
```

#### 5.2.2 In Expressions
In any statement that I make use of binary operators, put a blank space on both sides of the binary operator.

When calling methods, put a blank after opening parentheses and before closing it.

The use of parentheses in expressions, put a blank after opening parentheses and before closing it.

***
# PART THREE: HTML SOURCE FILES
## 1. Tags and Names
The following rules must be followed in HTML code:
* Elements names must be written using lower case.
* Attribute names should be written using lower case.
* Attribute values must be written using lower case.
* Close all tags related to HTML elements.
* Close all empty tags related to HTML elements.
* Always use double quotes to specify the attribute values.

## 2. Indentation and White Spaces
### 2.1 Line Length
When using an HTML editor is inconvenient a reading very long lines. For this line of code must be less than 80 characters.

### 2.2 Indentation Size
The indentation must consist of only **2 spaces**. Do not use TABS rather than spaces.

### 2.3 Blank Lines
Apply the following rules related to blank lines:

* Use a blank line to separate very large logic blocks.
* Use a blank line to separate elements except those that can be written on one line, such as the paragraph.

### 2.4 White Space
Apply the following rules related to blanks:

* Keep a blank space around the equal sign.
* Use a blank space between the backslash and the text.

## 3. Comments
### 3.1 Comments of a Single Line
For comments using only a line follow the example below:

```html
<!-- This a comment of a single line. -->
```

### 3.2 Block Comment
To block comments follow the example below:

```html
<!-- This is a block comment. 
       Use this when a comment does not fit on one line. -->
```

***
# References
* [Ruby Styleguide][ruby styleguide]
* [The Unofficial Ruby][unofficial ruby]
* [HTML Tutorial][html tutorial]
* [bbatsov][bbatsov]
* [RDoc][rdoc]

[introduction]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#introduction
[document organization]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#document-organization
[part one]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#part-one-ruby-source-files
[indentation]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#1-indentation
[comments]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#2-comments
[documentation comments]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#22-documentation-comments
[statements]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#3-statements
[instructions and structures]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#4-instructions-and-structures
[white spaces]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#5-white-spaces
[part three]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#part-three-html-source-files
[tags and names]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#1-tags-and-names
[indentation and white spaces]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#2-indentation-and-white-spaces
[comments]: https://github.com/SRA-UnBGama/SGD/wiki/Code-Convention#2-comments

[ruby styleguide]: https://github.com/styleguide/ruby
[unofficial ruby]: http://www.caliban.org/ruby/rubyguide.shtml
[html tutorial]: http://www.w3schools.com/html/
[bbatsov]: https://github.com/bbatsov/ruby-style-guide
[rdoc]: http://howtocode.com.br/ebooks/rdoc