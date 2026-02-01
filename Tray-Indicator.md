### New message Tray Indicator
* A new option `System >> Show Tray Indicator` was added in `v5.0.0` to display a small red dot when new messages are detected.
* The indicator will work normally when `Use Less Memory` is off.
### Background Checking
* When the `Use Less memory` option is on, you can configure the background checking for new messages in `Advanced >> Customize App >> Background Check`.
* You may choose an interval of time (1-5 minutes). Setting interval to `0` will disable background checking (default). 
* The app will wake up from sleep (low-memory state - unloaded webpage), load the webpage in the background, and check for new messages.
* It will unload the webpage again in 30 seconds. 
- To make it clear: 

- - Say you set the interval for `3 minutes`.

- - When app is hidden to tray (or starts in tray) 
```
> hidden to tray 
> wait 3 min... 
> load webpage in background (& check for messages)... 
> wait 30 secs... 
> go back to low-memory state (unload webpage) 
> wait 3 min... 
> (Repeat) ...............
```

> [!NOTE]
> If you are doing some intensive work (playing games, compiling gcc...), 
> Be mindful of this app. Best to turn off background checking temporarily, or quit app for the duration of the work. 
> If you have too many chats, the app will consume resources and may interfere with your work.

> [!TIP]
> I find that when I need to open WhatsApp frequently, best turn off `Use Less Memory`. It's just one toggle away. Turn it on later.
