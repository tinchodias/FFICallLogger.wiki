Welcome to the FFI Call Logger wiki.

This project gathers several tools, all of them are based on the fact that FFI calls execute this method: `TFSameThreadRunner>>#invokeFunction:withArguments:`. 
This project instruments such method using Reflectivity metalink to emit a Beacon signal on each FFI call.
All running Beacon loggers for that signal can record it.

Following sections show provided tools (or UIs) for watching these recordings.

Note: for the moment this is only implemented for `TFSameThreadRunner`.

---

# Call Logger

The call logger is a tool that records all calls that are not filtered. More detailed explanation below.


## Just-from-Workspace UI:

Instrument the FFI calls with:
```
TFLSignal install.
```

There is a singleton logger instance. Access it via:
```
TFLCallLogger instance.
```

The signals are emitted but only recorded when the logger is started. Control this state with:
```
TFLCallLogger start.
TFLCallLogger stop.
```

The logger has a circular collection that discards old signals when is full and new signals are recorded.
Use `TFLCallLogger instance entryCount: 20000` to change the limit.

The singleton instance can be nil-ed via:
```
TFLCallLogger resetInstance.
```

Note: The singleton is handy but `TFLCallLogger new` is available to use.

Check the filters protocol that allow avoiding record unwanted calls.

### What is the set of C functions called in Pharo World run loop?

This is an usage example for above's API:
```smalltalk
TFLCallLogger resetInstance.
TFLCallLogger instance start.
TFLSignal install.

"now, wait some time to record some FFI calls"

TFLCallLogger instance stop.
TFLSignal uninstall.

"inspect the set:"
(TFLCallLogger instance recordings collect: #functionName as: Set) sorted.
"... or inspect the samples grouped as a dictionary:"
TFLCallLogger instance recordings groupedBy: #functionName```
```


## Call Logger Spec UI

This is our most elaborated UI. It can be opened with: `TFLMainPresenter open`.

Make sure you click on "Install" button in the toolbar, and then click on "Start".

The recorded calls will start to appear on the bottom left table.

User can right-click on a call to perform several actions.
One of them is filtering, which can be useful since Pharo makes calls very frequently to SDL2, Freetype and Cairo and user might not be interested in all of them.

When user left-clicks on a call in the table, the call stack the led to that call appears at the right.

<img width="572" alt="main_" src="https://user-images.githubusercontent.com/3044265/204674916-e1f25083-f567-4a2e-bca9-d0cf7f99f2d3.png">

---

# Call per Second

The `TFLCallsPerSecondTracer` is a tool that, when running, it clears `Transcript` each second and prints a table with the FFI calls called in last second, with frequency. Example:

```
| #                 | calls/s |
|-------------------|---------|
| SDL_GetWindowSize |  647.35 |
| SDL_PollEvent     |  175.82 |
| SDL_GetModState   |   19.98 |
| SDL_RenderPresent |    5.99 |
| SDL_RenderCopy    |    5.99 |
| SDL_LockTexture   |    3.00 |
| SDL_UnlockTexture |    3.00 |
| SDL_GetMouseState |    2.00 |
| SDL_FreeCursor    |    1.00 |
| SDL_SetCursor     |    1.00 |
| SDL_CreateCursor  |    1.00 |
```

Open `Transcript` and evaluate:
```
t := TFLCallsPerSecondTracer new.
t start.
```
When you are done, evaluate `t stop.`

---

# Session calls

There is a tool to list the FFI calls performed on image startup.

Easy steps to use it:

1. Open the Pharo image from a terminal.
2. Customize `TFLSessionCallsLogger class>>#script` and `TFLSessionCallsLogger>>#shouldLog:`.
3. Evaluate `TFLSessionCallsLogger prepareAndQuit` to start recording and quit the image. 
4. Copy the `pharo-ui` command written on stdout.
5. Paste and execute it on the terminal.
6. Check a file that is created on the current working directory, with the recorded calls.

---


# Install

Evaluate in Pharo 10 or 11:

~~~Smalltalk
Metacello new
    baseline: 'FFICallLogger';
    repository: 'github://tinchodias/FFICallLogger';
    load.
~~~
