
# Overview


# Viewing Orphans and Stray Nodes



# Automatically Freed Objects
To help with freeing up objects GUT will automatically free the following objects at the end of the test.
* [Doubles](Doubles)
* [Partial Doubles](Partial-Doubles)

Calling `autofree` with one of these objects, or manually freeing them yourself will not have any adverse effects.

Although objects added with `add_child` will not show up as orphans, they do take up space and you may have assumed that these would be freed right away anyhow.  Due to how GUT handles tests, these children would not be freed until the end of the run which can suck up memory and it pollutes the output of `print_stray_nodes`.  GUT now frees them when the test is over.  Specifically GUT will free these after `after_each` is called but before the orphan count is printed.  This also occurs before `after_all`.

If you need to add a child that will not be freed you can add it to the root node via `get_tree().get_root().add_child(...)` or you can use the GUT method `add_persistant_child()`.  You will have to free these objects up yourself.

# Freeing Test Objects
Freeing up objects in your tests is tedious.  It adds additional lines of code that don't add anything to the test.  To aid in this GUT provides the `autofree` and `autoqfree` functions.  Anything passed to these methods will be freed up after the test runs.  These methods also `return` whatever is passed into them so you can chain them together to cut down on space.
```
var Foo = load('res://foo.gd')
var node = autofree(Node.new())
var bar_scene = autofree(load('res://bar.tscn').instance())
assert_null(autofree(Foo.new()).get_value(), 'default value is null')
```
`autofree` will call `free` on the object (if it is valid to) at the end of the test.  `autoqfree` will call `queue_free` on the object at the end of the test.  These objects are freed before the orphans are counted and will now show up in the count.

* oprhan count
* `assert_no_new_orphans`
* `autofree`
* `autoqfree`

# Testing for Leaks
GUT provides the `assert_no_new_orphans` method that will assert that the test has not created any new orphans.  Using this can be a little tricky in complicated test scripts.

`assert_no_new_orphans` strictly validates that at the time it executes the count of of orphans found is the same as before the test was run.  The "before" count is taken before `before_each` is called.  For this reason, it is suggested that these types of tests are done in an [Inner Test Class](Inner-Test-Classes) or standalone script with no extra bells or whistles.

`assert_no_new_orphans` cannot take into account anything you have called `autofree` on.  For one, it's impossible, and it wouldn't tell you much since freeing that object could cause leaks.

A good memory leak test will create an object, free it, and then verify that you have not created any new orphans.  Based on some bad practices I've done myself I would advise creating tests with and without a parent as appropriate.

```python
# res://test/unit/test_foo.gd
extends 'res://addons/gut/test.gd'
...

class TestLeaks:
    extends 'res://addons/gut/test.gd'
    var Foo = load('res://foo.gd')

    func test_no_leaks():
        var to_free = Foo.new()
        to_free.free()
        assert_not_new_orphans()

    func test_no_leaks_with_add_child():
        var to_free = Foo.new()
        add_child(to_free)
        to_free.free()
        assert_no_new_orphans()
```
