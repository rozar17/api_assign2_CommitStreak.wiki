# Ruby Object Types - Hashes

An unordered object-indexed collection of objects.  <br />

You cannot count the order of things in hashes  <br />

You have key-value pairs  <br />

Hashes are not in order  <br />

You search for labels  <br />
eg. find "phone bill"  <br />

Arrays when order matters  <br />
Hash when the label matters  <br />

Examples  <br />
```
$ irb

irb(main):001:0> person = ['Kevin', 'Skoglund', 'male', 'blue', 'blonde']
=> ["Kevin", "Skoglund", "male", "blue", "blonde"]
< 'first_name' => 'Kevin', 'last_name' => 'Skoglund' }
=> {"first_name"=>"Kevin", "last_name"=>"Skoglund"}

irb(main):003:0> person['first_name']
=> "Kevin"

irb(main):005:0> person.index('Kevin')
=> "first_name"

irb(main):006:0> person['last_name']
=> "Skoglund"

irb(main):007:0> person.index('Kevin')
=> "first_name"
<=>['a', 'b', 'c'], 'hello' => 'world', [10,20] => 'top'}
=> {1=>["a", "b", "c"], "hello"=>"world", [10, 20]=>"top"}

irb(main):009:0> mixed [1]
=> ["a", "b", "c"]


irb(main):011:0> mixed[[10,20]]
=> "top"

irb(main):012:0> mixed.keys
=> [1, "hello", [10, 20]]

irb(main):013:0> mixed.values
=> [["a", "b", "c"], "world", "top"]

irb(main):014:0> mixed.length
=> 3

irb(main):015:0> mixed.size
=> 3

irb(main):016:0> mixed.to_a
=> [[1, ["a", "b", "c"]], ["hello", "world"], [[10, 20], "top"]]

irb(main):017:0> mixed.clear
=> {}

irb(main):018:0> mixed = {}
=> {}

irb(main):019:0> person
=> {"first_name"=>"Kevin", "last_name"=>"Skoglund"}

irb(main):020:0> person['gender'] = 'male'
=> "male"

irb(main):021:0> person
=> {"first_name"=>"Kevin", "last_name"=>"Skoglund", "gender"=>"male"}
```