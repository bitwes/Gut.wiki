## Overview
There are some scenarios where it is desireable to run a test numerous times with different parameters.  You can do this in GUT by creating a test that has a single parameter that is defaulted to the GUT method `use_parameters`.

## Requirements:
* The test must have one and only one paramter.
* The parameter must be defaulted to call `use_parameters`.
* You must pass an array to `use_parameters`.  The test will be called once for each element in the array.
* If the parameter is not defaulted then it will cause a runtime error.
* If `use_parameters` is not called then GUT will only run the test once and will generate an error.

## Example
```python
extends 'res://addons/gut/test.gd'

var foo_params = [[1, 2, 3], ['a', 'b', 'c']]

func test_foo(params=use_parameters(foo_params)):
  var foo = Foo.new()
  var result = foo.do_something(params[0], params[1])
  assert_eq(result, params[2])

func generate_bar_params():
  # some logic to create an array of values
  return the_array_we_made

func test_bar(params=use_parameters(
    generate_bar_params())):
  # make assertions using params like in test_foo
  pass
```

In the example above `test_foo` will be called twice. The first time it is called the value of the `params` parameter will be `[1, 2, 3]`.  The second time it is called the value with be `['a', 'b', 'c']`.



## Helpers (ParameterFactory)

### named_parameters(names, values)

Creates an array of dictionaries.  It pairs up the names array with each set
of values in values.  If more names than values are specified then the missing
values will be filled with nulls.  If more values than names are specified
those values will be ignored.

Example:
```
ParameterFactory.named_parameters(['a', 'b'], [[1, 2], ['one', 'two']])
# returns [{a:1, b:2}, {a:'one', b:'two'}]

# extra values
ParameterFactory.named_parameters(['a'], [[1, 2], [3, 4]])
# returns [{a:1}, {a:3}]

# not enough values
ParameterFactory.named_parameters(['a', 'b'], [[1], 'oops', ['one', 'two']])
# returns [{a:1, b:null}, {a:'oops', b:null}, {a:'one', b:'two'}]
```
This allows you to increase readability of your parameterized tests:
```
var params = ParameterFactory.named_parameters(['foo', 'bar'], [[1, 2], ['one', 'two']])
func test_foo(p = use_parameters(params)):
	assert_ne(p.foo, p.bar)
```

### Others?
That's all the solid ideas I had for helpers.  If you would like to see another parameterized test parameter helper factory method make an issue!