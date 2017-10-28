# Ruby Object Types - Integers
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


