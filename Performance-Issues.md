If your MagicMirror run on PC class, there is not any problem for performance.

But If you use Raspberry Pi, `overflowRolling:1` with so many calendars and events makes your system severely slow or freezing. Especially in `month` view, you should try carefully. 
I recommend you don't use `overflowRolling:1` in `month` view on Raspberry Pi. In other views, use it carefully. If there are too many events in view, control your events counts or calendar. You can also hide overflowed events with `overflowHeight` or modifying `custom.css`.


And, when calendars are registered and parsed, I force the parser to have such a small interval for performance issue before reading next `.ics`. this will cause some time gap displaying parsed events.
