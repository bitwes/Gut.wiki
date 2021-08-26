

# Doubling `Input`
More info here, but this is the gist of it.



# `InputFactory`
`InputFactory` contains static helper methods for constructing `InputEvent`s that you can use with `Input.parse_input_event` or `send_event` on an `InputSender` instance.

### `InputEventAction`
`action_down(which, strength=1.0)`
`action_up(which, strength=1.0)`

### `InputEventKey`
`key_down(which)`
`key_up(which)`

### `InputEventMouseButton`
`mouse_double_click(position, global_position=null)`
`mouse_left_button_down(position, global_position=null)`
`mouse_left_button_up(position, global_position=null)`
`mouse_right_button_down(position, global_position=null)`
`mouse_right_button_up(position, global_position=null)`

### `InputEventMouseMotion`
`mouse_motion(position, global_position=null)`
`mouse_relative_motion(offset, last_motion_event=null, speed=Vector2(0, 0))`




# `InputSender`

### Recievers
* `new(r=null)`
* `add_receiver(obj)`
* `get_receivers()`

### General
* `send_event(event)`

### [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html)
* `key_down(which)`
* `key_up(which)`
* `key_echo()`

### [InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html)
* `action_down(which, strength=1.0)`
* `action_up(which, strength=1.0)`

### [InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html)
* `mouse_double_click(position, global_position=null)`
* `mouse_left_button_down(position, global_position=null)`
* `mouse_left_button_up(position, global_position=null)`
* `mouse_right_button_down(position, global_position=null)`
* `mouse_right_button_up(position, global_position=null)`

### [InputEventMouseMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventmousemotion.html)
* `mouse_motion(position, global_position=null)`
* `mouse_relative_motion(offset, speed=Vector2(0, 0))`
* `mouse_set_position(position, global_position=null)`

### Delay methods
* `wait(t)`
* `wait_frames(num_frames)`
