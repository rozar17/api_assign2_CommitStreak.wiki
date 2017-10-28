# Ruby Object Types - Array methods

Below are examples how its used:  <br />
Note: array.inspect below just returns the value of the array in a string format, hence with double quotes.  <br />
```
irb(main):001:0> array = [1,2,3,4,5]
=> [1, 2, 3, 4, 5]
irb(main):002:0> array2 = [1, "2", 3.0, 

["a", "b"], "dog"]
=> [1, "2", 3.0, ["a", "b"], "dog"]
irb(main):003:0> array.inspect
=> "[1, 2, 3, 4, 5]"
```


Examples are other examples of Array methods.  <br />
```
irb(main):004:0> array
=> [1, 2, 3, 4, 5]
irb(main):005:0> puts array
1
2
3
4
5
=> nil
irb(main):006:0> puts array.inspect
[1, 2, 3, 4, 5]
=> nil
irb(main):007:0> puts array2.inspect
[1, "2", 3.0, ["a", "b"], "dog"]
=> nil
irb(main):008:0> puts array2
1
2
3.0
a
b
dog
=> nil
```


Examples below means turn into a string.  <br />
```
irb(main):010:0> array2.to_s
=> "[1, \"2\", 3.0, [\"a\", \"b\"], 

\"dog\"]"
```


Examples are other examples of Array methods.  <br />
```
irb(main):011:0> array2.join
=> "123.0abdog"
irb(main):012:0> array2.join(", ")
=> "1, 2, 3.0, a, b, dog"
irb(main):013:0> x = "1,2,3,4,5"
=> "1,2,3,4,5"
irb(main):014:0> x.split(',')
=> ["1", "2", "3", "4", "5"]
```


