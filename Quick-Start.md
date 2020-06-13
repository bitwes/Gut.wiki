# Setup
Follow the install and setup steps in [[Install|Install]].

# [Creating Tests](Creating-Tests)
All tests must.
```
extends "res://addons/gut/test.gd"
```
There are various asserts and helpers that are listed [[here|Asserts-and-Methods]]

Setup and teardown methods:
* `before_all`
* `before_each`
* `after_each`
* `after_all`

Any method that starts with "test" will be run as a test.
``` python
extends "res://addons/gut/test.gd"

func test_assert_eq_number_not_equal():
	assert_eq(1, 2, "Should fail.  1 != 2")

func test_assert_eq_number_equal():
	assert_eq('asdf', 'asdf', "Should pass")
```

You can use inner classes to group tests together.  The class name must start with "Test" and it also must extend `test.gd`.
``` python
extends "res://addons/gut/test.gd"

class TestSomeAspects:
	extends "res://addons/gut/test.gd"

	func test_assert_eq_number_not_equal():
		assert_eq(1, 2, "Should fail.  1 != 2")

	func test_assert_eq_number_equal():
		assert_eq('asdf', 'asdf', "Should pass")

class TestOtherAspects:
	extends "res://addons/gut/test.gd"

	func test_assert_true_with_true():
		assert_true(true, "Should pass, true is true")
```

# [Doubles](Doubles)/[Spies](Spies)/[Stubs](Stubbing)
You can make a double of just about anything.  `double` returns a loaded class, not an instance.  Doubles extend the object to be doubled and have empty implmenetations for all methods defined in the script or parent scripts, but not parent GDScript methods that are not overloaded.  More details can be found [[here|Doubles]]

```python
var Foo = load('res://foo.gd')
var MyScene = load('res://my_scene.tscn')

var double_foo = double(Foo).new()
var double_scene = double(MyScene).instance()
var DoubleOther = double('res://other.gd')
var double_other1 = DoubleOther.new()
var double_other2 = DoubleOther.new()
```

You can stub your double to do different things.  Any unstubbed method that is called will generate a warning.  More info can be found [[here|Stubbing]]
```python
var double_foo = double('res://foo.gd').new()
stub(double_foo, 'bar').to_return(42)
stub(double_foo, 'something').to_call_super() # do what method would normally do
stub(double_foo, 'other_thing').to_return(null).when_passed(1, 2, 'c')
stub(double_foo, 'method').to_do_nothing()
```

You can spy on your doubles with various asserts and helpers.  More info can be found [[here|Spies]]
```python
var double_foo = double('res://foo.gd').new()
# do some actions
assert_called(double_foo, 'bar')
assert_not_called(double_foo, 'something')
assert_call_count(double_foo, 'call_me', 10)
# assert other_thing called with parameters in array.
assert_called(double_foo, 'other_thing', [1, 2, 'c'])
# Get an array of the parameters sent to the last
# call to call_me
var called_with_last = get_call_parameters(double_foo, 'call_me')
# get the parameters passed to the 4th call of `call_me`
var called_with_4 = get_call_parameters(double_foo, 'call_me', 4))
```

# [Partial Doubles](Parial-Doubles)
Partial doubles have all the same properties of a double except they retain the source functionality by default.  You can stub and spy on them just like a double, but anything not stubbed will behave as if it wasn't a double.  More info can be found [[here|Partial-Doubles]]
```python
var double_bar = double('res://bar.tscn').instance()
stub(double_bar, 'foo').to_do_nothing()
stub(double_bar, 'something').to_return(27).when_passed(32)
assert_called(double_bar, 'other_thing')
```

# [Parameterized Tests](ParameterizedTests)
You can send parameters to a test and have it run multiple times.  More info can be found [[here|ParameterizedTests]].
* The test must have one and only one parameter.
* That parameter must be defaulted to call `use_parameters`.
* The value passed to use_parameters should be an array, each element in the array will result in one execution of the test.
```python
var test_params = [[1, 2, 3], [4, 5, 6]]
func test_with_parameters(p=use_parameters(test_params)):
	assert_eq(p[0], p[2] - p[1])
```
There are helpers to make your parameters more readable.


# [Yielding](Yielding)
You can use `yield` in your tests if you need to.  If you want to wait for a cetain amount of time you can use `yield_for`.
```python
yield(yield_for(10), YIELD)
```
You can yield to a signal or an amount of time, whichever comes first with `yield_to`
```python
var my_obj = load('res://my_obj.gd').new()
yield(yield_to(my_obj, 'some_signal', 3), YIELD)
```
More info about yielding can be found [[here|Yielding]]

# [Memory Management](Memory-Management)
Call `autofree` on anything you want to be automatically freed up after your test.  This returns whatever you pass it so you can save a line of code.
```
var my_node = autofree(Node.new())
```

Orphan counts are displayed after each test/script that generates orphans and at the end of the run.  If you don't see output, then you don't have any orphans!  You can disable this feature if you want.

All objects created with `double` or `partial_double` are freed automatically.  Anything passed to `add_child` in your test is freed after the test.

You can assert you didn't make any new orphans with `assert_no_new_orphans`.  `assert_no_new_orphans` doesn't know about `autofree` and is run before these objects are freed.