# Control Structures

## Conditionals: if, else, elsif

Syntax:
```
if boolean
...
elsif boolean
...
else
...
end
```

Example of use:
```
if x < 10
 puts "Below 10"
elsif x > 20
 puts "over 20"
else
 puts "10-20"
end
```

Now open Git Bash
```
rozar@LENOVO-PC /c/Sites
$ irb

irb(main):006:0> name = "Kevin"
=> "Kevin"

irb(main):007:0> if name == "Bob"

irb(main):008:1> puts "Found Bob!"

irb(main):009:1> else

irb(main):010:1* puts "Not Bob..."

irb(main):011:1> end
Not Bob...
=> nil

irb(main):012:0> if name == "Kevin"

irb(main):013:1> puts "Found Kevin!"

irb(main):014:1> else

irb(main):015:1* puts "Not Kevin..."

irb(main):016:1> end
Found Kevin!
=> nil

irb(main):017:0> if name == "Bob"

irb(main):018:1> puts "Found him"

irb(main):019:1> elsif name == "Mary"

irb(main):020:1> puts "Found her"

irb(main):021:1> else

irb(main):022:1* puts "Not Bob or Mary"

irb(main):023:1> end
Not Bob or Mary
=> nil
```



## Conditionals: unless, case, ternary operator, or/or-equals

```
unless boolen
...
end

same as:

if !boolean
...
end
```

Ruby uses case not switch
```
case test-value
when boolean
...
when boolean
...
else
...
end
```


Ternary Operator example
```
if boolean
  code1
else
  code2
end
```
Above is written in Ternary Operator as:
```
boolean ? code1 :code2
```
eg.
```
puts x == 1 ? "one": "not one"
```



### or/or-equals
```
if y
  x = y
else
  x = z
end
```
Above is written as or/or-equal as:
```
x==y || z
```


```
unless x
 x = y
end
```
Above is written as or/or-equal as:
```
x||=y
```


## Loops
Loops uses:
* break = terminate the whole loop
* next = jump to the next loop
* redo = redo this loop
* retry = start the whole loop over


```
loop do
  ...
end
```


Examples of using break:
```
$ irb
irb(main):001:0> x = 0
=> 0
irb(main):002:0> loop do
irb(main):003:1* x += 2
irb(main):004:1> break if x >= 20
irb(main):005:1> puts x
irb(main):006:1> end
2
4
6
8
10
12
14
16
18
=> nil
```



Examples of using next:
```
irb(main):007:0> x = 0
=> 0
irb(main):008:0> loop do
irb(main):009:1* x += 2
irb(main):010:1> break if x >= 20
irb(main):011:1> next if x ==6
irb(main):012:1> puts x
irb(main):013:1> end
2
4
8
10
12
14
16
18
=> nil
```

Other Loops:
```
while boolean
  ...
end

until boolean
  ...
end
```







## Iterators

Example code
```
x = 0
while x < 5
 puts "Hello"
 x += 1
end
```
is written in Ruby like:
```
5.times do
 puts "Hello"
end
```

Other examples in Ruby
```
1.upto(5){puts "Hello"}
5downto(1){puts "Hello"}
(1..5).each{puts "Hello"} 
```
The last code above take each item in this range and do this code block. <br />



Other Iterators:
* Integers / floats: times, upto, downto, step
* Range: each, step
* String: each, each_line, each_byte
* Array: each, each_index, each_with_index
* Hash: each, each_key, each_value, each_pair