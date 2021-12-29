# Input Sender
The `InputSender` class can be used to send `InputEvent*` events to various objects.  It also allows you to script out a series of inputs and play them back in real time.  Some examples of use would be to:
* Verify that jump height depends on how long the jump button is pressed.
* Double tap a direction performs a dash.
* Down, Down Forward, Forward + punch throws a fireball.

# Methods
|
[add_receiver](#add_receiver)|
[get_receivers](#get_receivers)|
[release_all](#release_all)|
[clear](#clear)|
[is_idle](#is_idle)|
[send_event](#send_event)|
[wait](#wait)|
[wait_frames](#wait_frames)|
[wait_secs](#wait_secs)|
[hold_for](#hold_for)|
[mouse_set_position](#mouse_set_position)|

# Sending InputEvents
|
[action_down](#action_down)|
[action_up](#action_up)|
[key_down](#key_down)|
[key_echo](#key_echo)|
[key_up](#key_up)|
[mouse_double_click](#mouse_double_click)|
[mouse_left_button_down](#mouse_left_button_down)|
[mouse_left_button_up](#mouse_left_button_up)|
[mouse_motion](#mouse_motion)|
[mouse_relative_motion](#mouse_relative_motion)|
[mouse_right_button_down](#mouse_right_button_down)|
[mouse_right_button_up](#mouse_right_button_up)|

# Signals
* `idle` - Emitted when all events in the input queue have been sent.


# Usage
* InputSender
* Recievers
    * Order events are sent (place in queue, `_input`, `_gui_input`, `_unhandled_input`)
* `Input` as Reciever
    * Need to `release_all` and `clear`
* release_all
* wait_secs
* wait_frames
* wait (secs and frame format)
* hold_for
* idle signal

# Examples
These are examples of scripting out inputs and sending them to `Input`.  The `Player` class in these examples would be handling input in `_process_physics`.
``` gdscript
extends GutTest

# When sending events to Input the InputSender instance should be defined at
# the class level so that you can easily clear it between tests in after_each.
var _sender = InputSender.new(Input)

# IMPORTANT:  When using Input as the receiver of events you should always
#             release_all and clear the InputSender so that any
#             actions/keys/buttons that are not released in a test are released
#             before the next test runs.  "down" events will not be sent by
#             Input if the action/button/etc is currently "down".
func after_each():
    _sender.release_all()
    _sender.clear()


func test_tapping_jump_jumps_certain_height():
    var player = add_child_autofree(Player.new())

    _sender.action_down("jump").hold_for(.1)
    yield(_sender, 'idle')

    assert_between(player.position.y, 4, 5)

func test_holding_jump_jumps_higher():
    var player = add_child_autofree(Player.new())

    _sender.action_down("jump").hold_for(.75)
    yield(_sender, 'idle')

    assert_between(player.position.y, 7, 8)

func test_fireball_input():
    var player = add_child_autofree(Player.new())

    _sender.action_down("down").hold_for(.1)\
        .action_down("down_forward").hold_for(.1)\
        .action_down("forward").key_down("FP")
    yield(_sender, 'idle')

    assert_true(player.is_throwing_fireball())

```

# Functions
__<a name="new">new(receiver=null)</a>__<br/>
The optional receiver will be added to the list of recievers.

__<a name="add_receiver">add_receiver(obj)</a>__<br/>
Add an object to receive input events.

__<a name="get_receivers">get_receivers()</a>__<br/>
Returns the receivers that have been added.

__<a name="release_all">release_all()</a>__<br/>
Releases all `InputEventKey`, `InputEventAction`, and `InputEventMouseButton` events that have passed through the `InputSender`.  These events could have been generated via the various `_down` methods or passed to `send_event`.

This will send the "release" event (`pressed = false`) to all receivers.  This should be done between each test when using `Input` as a receiver.

__<a name="clear">clear()</a>__<br/>
Clears the input queue and any state such as the last event sent and any pressed actions/buttons.  Does not clear the list of receivers.

This should be done between each test when the `InputSender` is a class level variable so that state does not leak between tests.

__<a name="is_idle">is_idle()</a>__<br/>
Returns true if the input queue has items to be processed, false if not.

__<a name="wait">wait(t)</a>__<br/>
Adds a delay between the last input queue item added and any queue item added next.  By default this will wait `t` seconds.  You can specify a number of frames to wait by passing a string composed of a number and "f".  For example `wait("5f")` will wait 5 frames.

__<a name="wait_frames">wait_frames(num_frames)</a>__<br/>
Same as `wait` but only accepts a number of frames to wait.

__<a name="wait_secs">wait_secs(num_secs)</a>__<br/>
Same as `wait` but only accepts a number of seconds to wait.

__<a name="hold_for">hold_for(duration)</a>__<br/>
This is a special `wait` that will emit the previous input queue item with `pressed = false` after a delay.  If you pass a number then it will wait that many seconds.  You can also use the `"4f"` format to wait a specific number of frames.

For example `sender.action_down('jump').hold_for("10f")` will cause two `InputEventAction` instances to be sent.  The "jump-down" event from `action_down` and then a "jump-up" event after 10 frames.
```

```

# Sending InputEvents
__<a name="send_event">send_event(event)</a>__<br/>
__<a name="key_up">key_up(which)</a>__<br/>
__<a name="key_down">key_down(which)</a>__<br/>
__<a name="key_echo">key_echo()</a>__<br/>
__<a name="action_up">action_up(which, strength=1.0)</a>__<br/>
__<a name="action_down">action_down(which, strength=1.0)</a>__<br/>
__<a name="mouse_left_button_down">mouse_left_button_down(position, global_position=null)</a>__<br/>
__<a name="mouse_left_button_up">mouse_left_button_up(position, global_position=null)</a>__<br/>
__<a name="mouse_double_click">mouse_double_click(position, global_position=null)</a>__<br/>
__<a name="mouse_right_button_down">mouse_right_button_down(position, global_position=null)</a>__<br/>
__<a name="mouse_right_button_up">mouse_right_button_up(position, global_position=null)</a>__<br/>
__<a name="mouse_motion(">mouse_motion(position, global_position=null)</a>__<br/>
__<a name="mouse_relative_motion">mouse_relative_motion(offset, speed=Vector2(0, 0))</a>__<br/>
__<a name="mouse_set_position">mouse_set_position(position, global_position=null)</a>__<br/>
