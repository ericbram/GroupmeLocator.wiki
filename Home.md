Welcome to the GroupmeLocator wiki!

The Groupme Locator app is meant to run in the background.  Once the app is opened for the first time, an Alarm Manager is set to run every 5 minutes, whether or not you have the application visible.  It will keep running persistently until you explicitly kill the app.  This is due to an interesting fact of the Android OS--which I didn't know when I first built this--if you're app isn't the current foreground app, it's basically allowed to cleanup (..kill..) you're app whenever it wants.  I feel like there has to be a way around this, but I haven't had time to go back and do more research.

Since it's meant to run in the background, the main screen is pretty bare for the time being...

![](http://i.imgur.com/wTT3tYs.png)

However, clicking on the settings button reveals 2 options:

![](http://i.imgur.com/kTI9q1u.png)

The first thing you'll probably want to do is add your Groupme Bot ID.  If you don't know what that is, please see the tutorial here:  https://dev.groupme.com/tutorials/bots.  Once you obtain the ID, please enter it here:

![](http://i.imgur.com/UT0wOF2.png)

This will be stored in persistent data storage.  Entering a new Bot ID will overwrite what was previously there.

Second, you want to add locations for which to track yourself!  Do this by going to the first option in the settings dropdown.  At this page, you can enter a colloquial name for the location you are tracking, as well as the acceptable radius for which you are to be considered in, or out of, that location.  The location itself will automatically be obtained for you at the time you click the Add Location button.  NOTE:  it is a good idea to add a location after you've been there for some time--depending on what type of location services you have enabled on your phone, the location services might not have updated to your most recent location if you have just arrived there.
![](http://i.imgur.com/80n0hNR.png)

At this point, you can click the Home button on your Android device to leave the GroupmeLocator App, allowing it to run in the background.  It will report when you enter a new location that you have saved, as well as when you leave it.