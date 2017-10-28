# Ruby Object Types - Arrays

Array is an ordered, integer-indexed (index according to their position in the array) collection of objects  <br />


Any objects can go in the arrays:  <br />
* Strings
* Numbers
* Other arrays
* Mixed types


All arrays are indexed starting at '0'  <br />

```
irb(main):041:0> data_set = []
=> []
irb(main):042:0> data_set = ["a", "b", 

"c"]
=> ["a", "b", "c"]
irb(main):043:0> data_set[1]
=> "b"
irb(main):044:0> data_set[0]
=> "a"
irb(main):045:0> data_set[2]
=> "c"
irb(main):046:0> data_set[3]
=> nil
```

Example below replaces the content of data_set[0] to "d"  <br />
```
irb(main):047:0> data_set[0] = "d"
=> "d"
irb(main):048:0> data_set
=> ["d", "b", "c"]
```

Example below appends data to data_set  <br />
```
irb(main):049:0> data_set << "e"
=> ["d", "b", "c", "e"]
```


Example below takes out data from data_set  <br />
```
irb(main):050:0> data_set[1] = nil
=> nil
irb(main):051:0> data_set
=> ["d", nil, "c", "e"]
```



Clear data_set, returns an empty array  <br />
```
irb(main):052:0> data_set.clear
=> []
irb(main):053:0> data_set
=> []
```



Example below also returns an empty array  <br />
```
irb(main):057:0> data_set = []
=> []
irb(main):058:0> data_set.class
=> Array
```



Example below is no longer an array.  <br />
It says the class is Nil  <br />
```
irb(main):055:0> data_set = nil
=> nil
irb(main):056:0> data_set.class
=> NilClass
```

