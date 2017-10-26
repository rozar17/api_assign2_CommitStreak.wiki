# Variables in Ruby
  * not objects  <br />
  * keep track of our objects  <br />
  * stores objects eg. in below example, 1   <br />

is an object  <br />
* x is pointing to an object '1'
* 2 is also an object below 
* 3 is also an object below 
* in previous exercise where it returned 'nil', 'nil' is also an object 
Everything is an object in ruby except for variables  <br />
Variables just allows us to point to objects  <br />


```
$ irb
irb(main):001:0> x + 2
NameError: undefined local variable or 

method 'x' for mai
        from (irb):1
        from 

c:/RailsInstaller/Ruby2.2.0/bin/irb:11:in 

<

irb(main):002:0> x = 1
=> 1
irb(main):003:0> x + 2
=> 3
irb(main):004:0>

```

## How to define a variable in Ruby
by starting with lowercase letter and using underscore. For example:  <br />

```
$ irb
irb(main):001:0> first_variable = 3
=> 3
irb(main):002:0> aw_counter = 100
=> 100
irb(main):003:0> articles_written = 100
=> 100
irb(main):004:0> a = 100
=> 100
irb(main):006:0> b = a
=> 100
irb(main):007:0> a = 50
=> 50
irb(main):008:0> b
=> 100
```

The above variable 'b' remained 100 because its a pointer where 'a' which was 100 at the time was pointed to 'b'


## Variable scope
Global	$variable
Class	@@variable
Instance	@variable
Local	variable
Block	variable



## Integers
Are:  <br />
integers  <br />
floating-points (decimal numbers)  <br />

The example below 4 ** 2 means '4 to the second power'  <br />

Below are examples of using Integers in Ruby  <br />
```
$ irb
irb(main):001:0> 1 + 1
=> 2
irb(main):002:0> x = 2
=> 2
irb(main):003:0> 4 / 2
=> 2
irb(main):004:0> 4 * 2
=> 8
irb(main):005:0> 4 - 2
=> 2
irb(main):006:0> 4 ** 2
=> 16
irb(main):002:0> x = 4
=> 4
irb(main):003:0> x += 2
=> 6
irb(main):004:0> x
=> 6
irb(main):005:0>
```


## Sub-classes of Integer

Ruby switches between Fixnum and Bignum to determine which sub-class integer to use  <br />

'abs' below means absolute value method  <br />
200.next => returns the next integer number  <br />

Examples of use:  <br />
```
irb(main):005:0> 1234.class
=> Fixnum
irb(main):006:0> 123456789123456789.class
=> Bignum
irb(main):007:0> -200.abs
=> 200
irb(main):008:0> 200.next
=> 201
```


## Floats class
also known as decimal or number with precisions  <br />

Below are examples of using Floats in Ruby  <br />
```
rozar@LENOVO-PC /c/Sites
$ irb
irb(main):001:0> 12345.6789
=> 12345.6789
irb(main):002:0> 12345.6789.class
=> Float
irb(main):003:0> x = 10
=> 10
irb(main):004:0> y = 10.0
=> 10.0
irb(main):005:0> x.class
=> Fixnum
irb(main):006:0> y.class
=> Float
irb(main):007:0> x + 1
=> 11
irb(main):008:0> y + 1
=> 11.0
irb(main):009:0> x + 1.0
=> 11.0
irb(main):010:0> 10/3
=> 3
irb(main):011:0> 10.0 / 3
=> 3.3333333333333335
irb(main):012:0> 10/ 3.0
=> 3.3333333333333335
irb(main):013:0> 12345.6789.round
=> 12346
irb(main):014:0> 12345.6789.to_i
=> 12345
irb(main):015:0> 12345.6789.floor
=> 12345
irb(main):016:0> 12345.6789.ceil
=> 12346
irb(main):017:0>
```


## String class
Below are examples of using String in Ruby  <br />
```
irb(main):018:0> "Hello"
=> "Hello"
irb(main):019:0> 'Hello'
=> "Hello"
irb(main):020:0> greeting = "Hello"
=> "Hello"
irb(main):021:0> target = 'world'
=> "world"
irb(main):022:0> greeting + ' ' + target
=> "Hello world"
irb(main):023:0> "Gabba"*5
=> "GabbaGabbaGabbaGabbaGabba"
irb(main):024:0> '1' * 5
=> "11111"
irb(main):025:0> 'I\'m escaped.'
=> "I'm escaped."
irb(main):026:0> "I said, \"I'm escaped.

\""
=> "I said, \"I'm escaped.\""
irb(main):027:0> "3\\I said, \"I'm 

escaped.\""
=> "3\\I said, \"I'm escaped.\""
irb(main):028:0> puts "3\\I said, \"I'm 

escaped.\""
3\I said, "I'm escaped."
=> nil
irb(main):029:0> puts "\ta\tb\nc\nd"
        a       b
c
d
=> nil
irb(main):030:0> puts '\ta\tb\nc\nd'
\ta\tb\nc\nd
=> nil
irb(main):031:0> puts "I want to say #

{greeting} #{target}."
I want to say Hello world.
=> nil
irb(main):032:0> puts 'I want to say #

{greeting} #{target}.'
I want to say #{greeting} #{target}.
=> nil
irb(main):033:0> puts "1 + 1 = #{1 + 1}"
1 + 1 = 2
=> nil
irb(main):034:0> "Hello".reverse
=> "olleH"
irb(main):035:0> "Hello".capitalize
=> "Hello"
irb(main):036:0> "Hello".downcase
=> "hello"
irb(main):037:0> "Hello".upcase
=> "HELLO"
irb(main):038:0> "Hello".length
=> 5
irb(main):039:0> "Hello".reverse.upcase
=> "OLLEH"
irb(main):040:0> 

"Hello".reverse.upcase.length
=> 5
irb(main):041:0>
```

