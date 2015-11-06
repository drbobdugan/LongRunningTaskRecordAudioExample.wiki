## LongRunningTaskRecordAudioExample

A minimized project that demonstrates how create a long running iOS background task using record audio.  The bulk of the project is a minimally modified version an AVFoundation Framework Tutorial on appcoda.com by Yiqi Shi and Raymond from Purple Development [link](http://www.appcoda.com/ios-avfoundation-framework-tutorial).  Comments were added, code to detect when app was in the background was added, and some code was modified to force the app to become active when the app was running in the background.

The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskRecordAudioExample/Screenshot.png" height=500/>

- `Record`: record audio
- `Play`: play recorded audio
- `Stop`: stop record/play

Once the `Record` button is pressed the user can record 10 seconds of audio.  During this interval the user can stop recording by pressing the `Stop` button.  Pressing the `Play` button replays the recorded audio.

While application is in background and suspended (e.g. press the home button and swipe to another application) AND the recorder is active, iOS treats the application as a long-running background task with INFINITE time.  To uncover this behavior I modified the recorder so that it recorded for a 10 second interval:

    [recorder recordForDuration:10];

If app is put in the background, app is recording, and app recording interval is allowed to expire while still in background then the delegate method `AVAudioRecorderDelegate -> audioRecorderDidFinishRecording:successfully:` will be called.  This method has a debugging statement which prints out the amount of background time remaining (Infinite).  See the following console output:

    2015-11-06 10:01:28.651 LongRunningTaskRecordAudioExample[2023:531672] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-06 10:01:28.849 LongRunningTaskRecordAudioExample[2023:531672] -[AppDelegate applicationDidBecomeActive:]
    2015-11-06 10:01:34.482 LongRunningTaskRecordAudioExample[2023:531672] -[AppDelegate applicationWillResignActive:]
    2015-11-06 10:01:35.107 LongRunningTaskRecordAudioExample[2023:531672] -[AppDelegate applicationDidEnterBackground:]
    2015-11-06 10:01:42.748 LongRunningTaskRecordAudioExample[2023:531672] -[ViewController audioRecorderDidFinishRecording:successfully:]
    2015-11-06 10:01:42.755 LongRunningTaskRecordAudioExample[2023:531672] State: Background, BackgroundTimeRemaining: Infinite
 