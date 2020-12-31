# A better API

## Overview

The current &tau; API is pretty good. Simple and powerful.
But some times has passed since the introduction of V5.0.0, and it is now time to clean some points.

The main point that must be addressed is probably the concept of Audio Session.
Audio Session in &tau; was a bright idea, ... and finally not a good idea at all 👎 .
The major problem is that iOS does support **ONLY ONE SESSION PER APP**. 

Because of that, when the App open several Player, the Audio Session parameters specified in `openAudioSession()`
overwrites the parameters specified by the previous sessions.

Same for the Recorder. Many App will want to open both a Recorder and a Player. But on iOS,
only the last `openAudioSession()` parameters will be kept.  This is bad and we must compose with
the iOS limitations.

Another point, (always around the concept of Audio Session) is that during `openAudioSession()` of
a Recorder, the App can specify things like _SetAudioFocus(DuckOthers)_ which is completely stupid.
`DuckOthers`, `KeepOthers`, `StopOthers` are for the Player. Not the Recorder.

A third, minor point, with `openAudioSession()` is that this verb returns a Future.
The application **must not** do anything with his Player or Recorder until this Future is completed.
Almost **ALL** the App will have to insert some code to handle that.
It would be much more smart for the App not having to manage this inconvenient behavior.
Specially when the `openAudioSession()` is done during `initState()` (which is very often the case).
`initState()` cannot await the completions of a Future. 

In Fine (this is latin 😆 ) we (I) think that we must throw away this f***ing naughty verb (`openAudioSession()`).

---------------------------------

## FlutterSoundRecorder

### The constructor

Actually, the constructor does nothing. And I think that it is OK like that.
@bsutton insisted that the constructor must `open()` the Recorder.

I do not agree with him. In Dart there is no `Destructors`. But a Recorder **must** be closed
when finished with it. It is much more clean to pair `close()` with `open()` and not pair `close()` with a constructor.

Also, much of the time, the constructor is called during a variable initialization.
I do not like that a variable initialization does much work (like opening a Flutter Channel and
creating a corresponding object in iOS or Android). It is easier to handle
exceptions inside a procedure and not in a variable initialization.

And if an App wants to create and open a Recorder, because `open()` does not return a future, it can now do something very simple : 
```
     myRecorder = FlutterSoundRecorder().open();
```
The constructor can have an optional parameter : `logLevel`. This parameter specify
the kind of logs the App is interested by.

It is really important that this parameter is at least "Informations" before submitting
a Problem Report to us. We really need logs to understand (and debug) your issues.

### `open()` and `close()`

`open()` returns the Recorder itself. So, it is convenient for the App to do cascading : 
```
     myRecorder = FlutterSoundRecorder().open();
     ...
     ...
     myRecorder.close();
```

`open()` and `close()` has no parameters. As you have already understood, each opened Recorder must be closed.
What does `open()` do is a secret and the App does not need to know that. But I will tell you the truth:
the only purpose of `open()` is to create a new corresponding object inside iOS or Android. That's it.
It has nothing to do with Audio Session, Audio Focus and things like that.

It is safe to `close()` a Recorder in any state. The App can use it to recover a clean state,
or to clean everything when leaving a Form.
- `close()` will stop any recording in progress. It is not necessary to `stop()` it before.
- `close()` on a already close Recorder is a NO-OP.



### `closeAllRecorders()`

This verb loops on all the open Recorders and closes them.
Most of the time, the App has only one recorder, so this verb is not really useful.
But it can be elegant to do : 
```
void dispose()
{
      FlutterSoundRecorder.closeAllRecorders();
      FlutterSoundPlayer.closeAllPlayers();
      super.init();
}
```
without any supposition on which recorders or players really exist.

### `record()`

- If the Recorder is close, an exception is thrown.
- If the Recorder is currently doing `open()`, &tau; will await silently the end of opening.
- If the Recorder is already recording, &tau; will `stop()` it before anything else.
- &tau; does not take care of the recording permission. It is the App responsibility to check or require the Recording permission. [Permission_handler](https://pub.dev/packages/permission_handler) is probably useful to do that. An exception is thrown on Android if the App does not have the recording permission.

`record()` has five parameters : 

#### 1. The Codec

#### 2. The input object

#### 3. The output object

#### 4. The reporting frequency

#### 5. The report callback

---------------------------------

## FlutterSoundPlayer

---------------------------------

## FlutterSoundHelper

-----------------------------------

## UIWidget
