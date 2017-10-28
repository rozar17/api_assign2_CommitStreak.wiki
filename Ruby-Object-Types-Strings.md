# Ruby Object Types - Strings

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