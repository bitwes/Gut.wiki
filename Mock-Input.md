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
