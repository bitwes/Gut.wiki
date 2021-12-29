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

# Signals
* idle - Emitted when all events in the input queue have been sent.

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



add_receiver(obj)
get_receivers()

release_all()
clear()
is_idle()

send_event(event)
key_up(which)
key_down(which)
key_echo()

action_up(which, strength=1.0)
action_down(which, strength=1.0)

mouse_left_button_down(position, global_position=null)
mouse_left_button_up(position, global_position=null)

mouse_double_click(position, global_position=null)

mouse_right_button_down(position, global_position=null)
mouse_right_button_up(position, global_position=null)

mouse_motion(position, global_position=null)
mouse_relative_motion(offset, speed=Vector2(0, 0))
mouse_set_position(position, global_position=null)

wait(t)
wait_frames(num_frames)
wait_secs(num_secs)
hold_for(duration)
