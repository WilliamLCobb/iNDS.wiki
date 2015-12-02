Contents
========

- [Requirements](#requirements)
- [Building INDS](#building-INDS)
    - [Getting the Source](#getting-the-source)
    - [Updating Previous Checkouts](#updating-previous-checkouts)
    - [Building for iOS](#building-for-ios)
    - [Updating](#updating)

Requirements
============

- A Mac, preferably running the latest version of OS X (currently 10.11.x El Capitan)
- Xcode 7+
- iOS 9 SDK 
- [Free Apple Developer Account](http://developer.apple.com)

Building INDS
===================

Getting the Source
------------------

You should always checkout the latest source code from git so that you benefit from the latest bug fixes and features. You can download from the releases page if you don't want to or can't use Git for whatever reason, but just know that those releases will likely be out of date. Open Terminal and type:

`git clone https://github.com/WilliamLCobb/iNDS.git`

Updating Previous Checkouts
---------------------------

If you've already cloned the repo and just want to update, run the following command from within the INDS source folder:

`git pull origin master`

If you've made changes, git will tell you that you your changes would be overwritten by the merge. The easiest way around this is to reset the repo and pull, and then make your changes again, (since the only change you should be making is to the Bundle ID, this shouldn't be an issue).

```
git reset --hard HEAD
git pull origin master
```

If all else fails, delete the INDS folder and start over. Git is hard if you don't know what you're doing, and I could fill an entire page with git commands, but cloning from scratch is by far the easiest and fastest option when things go wrong.

Alternatively, you could use a GUI Git client, like [Github Dektop](https://desktop.github.com/) - but it wouldn't be the easiest method.

Building for iOS
-----------------

- Open the iNDS.xcodeproj
- Open Xcode preferences, and from the Accounts tab, sign in with your developer account.
- From the project settings, select your Development Team and update the bundle ID to something unique
[URL=http://s166.photobucket.com/user/pmp174/media/Screen%20Shot%2086_zpsvuhi1sbe.png.html][IMG]http://i166.photobucket.com/albums/u85/pmp174/Screen%20Shot%2086_zpsvuhi1sbe.png[/IMG][/URL]
- Select **'INDS'** from the Scheme menu
- Select your connected iOS device from the device menu
- Hit the Run button.
- You might see a message saying there are no signing identities found. Just press "Fix it" and rebuild.
- INDS will compile and run on your iOS device.
- Close INDS and unplug your device, you're done. Enjoy!


Updating
--------

If you already have INDS installed and you want to get the new features or bug fixes, follow the steps above for updating your source, and then build to your device as normal. The only issue is that you need to use the same Bundle ID when updating as you set when you first installed. If you don't you'll end up installing two versions of INDS side-by-side.