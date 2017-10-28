# Ruby Object Types - Variables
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





