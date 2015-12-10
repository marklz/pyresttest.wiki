## Extractor: jmespath
The 'jmespath' extractor provides fulll [JMESPath](http://jmespath.org/) implementation to grab data from JSON and requires jmespath library to be available for import. Full range of JMESPath expressions is supported.

**Example:**
Given this JSON:
```json
{
   "test1" : {"a": "foo", "b": "bar", "c": "baz"},
   "test2" : {"a": {"b": {"c": {"d": "value"}}}},
   "test3" : ["a", "b", "c", "d", "e", "f"],
   "test4" : {
      "a": {
        "b": {
          "c": [
            {"d": [0, [1, 2]]},
            {"d": [3, 4]}
          ]
        }
      } },
   "test5" : [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
   "test6" : {
      "people": [
         {"first": "James", "last": "d"},
         {"first": "Jacob", "last": "e"},
         {"first": "Jayden", "last": "f"},
         {"missing": "different"}
      ],
      "foo": {"bar": "baz"}
   }
[comment],
[comment]   "test7" : {
[comment]      "ops": {
[comment]         "functionA": {"numArgs": 2},
[comment]         "functionB": {"numArgs": 3},
[comment]         "functionC": {"variadic": 4}
[comment]      }
[comment]   },
[comment]   "test8" : {
[comment]      "reservations": [
[comment]         { "instances": [ {"state": "running"}, {"state": "stopped"} ] },
[comment]         { "instances": [ {"state": "terminated"}, {"state": "runnning"} ] }
[comment]      ]
[comment]   },
[comment]   "test9" : [ [0, 1], 2, [3], 4, [5, [6, 7]] ],
[comment]   "test10" : { "machines": [ {"name": "a", "state": "running"}, {"name": "b", "state": "stopped"}, {"name": "c", "state": "running"} ] },
[comment]:   "test11" : {
[comment]:      "people": [
[comment]:         { "name": "b", "age": 30, "state": {"hired": "ooo"} },
[comment]:         { "name": "a", "age": 50, "state": {"fired": "ooo"} },
[comment]:         { "name": "c", "age": 40, "state": {"hired": "atwork"} } ]
[comment]: <> (} , )
[comment]: <> ("test12" : { "myarray": [ "foo", "foobar", "barfoo", "bar", "baz", "barbaz", "barfoobaz" ] })
}
```

| Query                           | Output                        |
|---------------------------------|-------------------------------|
| ```'test1.a'```                 | ```"foo"```                   |
| ```'test1.b'```                 | ```"bar"```                   |
| ```'test1.c'```                 | ```"baz"```                   |
| ```'test2.a.b.c.d'```           | ```"value"```                 |
| ```'test3[1]'```                | ```"b"``` |
|```'test4.a.b.c[0].d[1][0]'``` | ```1``` |
|```'length(test5[0:5])'``` | ```5``` |
|```'test5[1:3]'``` | ```'[1, 2]'``` |
|```'test5[::2]'``` | ```'[0, 2, 4, 6, 8]'``` |
|```'test5[5:0:-1]'``` | ```'[5, 4, 3, 2, 1]'``` |
|```'test6.people[*].first'``` | ```"['James', 'Jacob', 'Jayden']"``` |
|```'test6.people[:2].first'``` | ```"['James', 'Jacob']"``` |
|```'test6.people[*].first | [0]'``` | ```'James'``` |
|```'test7.ops.*.numArgs'``` | ```'[2, 3]'``` |
|```'test8.reservations[*].instances[*].state'``` | ```"[['running', 'stopped'], ['terminated', 'runnning']]"``` |
|```'test9[]'``` | ```'[0, 1, 2, 3, 4, 5, [6, 7]]'``` |
|```"test10.machines[?state=='running'].name"``` | ```"['a', 'c']"``` |
|```"test10.machines[?state!='running'][name, state] | [0]"``` | ```"['b', 'stopped']"``` |
|```'length(test11.people)'``` | ```3``` |
|```'max_by(test11.people, &age).name'``` | ```'a'``` |
|```"test12.myarray[?contains(@, 'foo') == `true`]"``` | ```"['foo', 'foobar', 'barfoo', 'barfoobaz']"``` |