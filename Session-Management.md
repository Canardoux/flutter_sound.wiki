Flutter Sound 6.x, 7.x and 8.x has several verbs and parameters to try to handle the Audio Session.

Unfortunately, iOS can have only one session per App.
This has two consequences : 
1. Flutter Sound has compatibility issues with other plugins (like Just Audio)
2. There are some strange effects on iOS when Flutter Sound tries to manage several Flutter Sound Players or Recorders

Because of the iOS limitations, the only correct solution is to manage the Audio Sessions inside a central library.
(Just)Audio Session is one possible central plugin doing that.

But there is a problem : 
If we remove from Flutter Sound everything about session management, then the `startPlayer()` verb will not be able to play on the speaker if the App did not use (Just)Audio Session before, for setting the correct flags inside the iOS session

This means that **almost all App** will have to depend on (Just)Audio Session plugin and will have to add some code to call to it.

We must decide : 
- (1) - We remove completely the Audio Session management from Flutter Sound
- (2) - We keep the current API for Flutter Sound 9.0

-----

We must vote.
My own vote is (2) : keep the current code.

This choice is because I am not 100% sure that everybody will not have some backward compatibility.
Actually we have no Problem Report on this subject. So better not to change anything