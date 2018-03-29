## General Questions

#### &#8226; Can I get banned from Kantai Collection by using this tool?

Yes. It really depends on how you use it, but I make no guarantees either way. Please refer to the first section of the disclaimer in the README on the [main page of the repo](https://github.com/mrmin123/kcauto-kai).

#### &#8226; Is it possible that I can lose a ship by using this tool?

Yes. Highly unlikely, but I make no guarantees either way. Please refer to the second section of the disclaimer in the README on the [main page of the repo](https://github.com/mrmin123/kcauto-kai).

#### &#8226; Can I do other stuff on my machine while using kcauto-kai?

Yes and no. The tooling used by kcauto-kai works by taking control of the mouse and keyboard, meaning that most of the time, trying to use your machine while kcauto-kai operates will interfere with its automation process. There are, however, specific safe periods when the user can interact with the game or machine while kcauto-kai is running.

#### &#8226; What are the safe periods when the user can interact with the game or machine while kcauto-kai is running?

The are two specific safe periods:
* When kcauto-kai is between cycles &mdash; a ~15 second window between when the stats are printed on the console and when kcauto-kai begins its next cycle; this window will be longer if kcauto-kai does not have anything to do the next cycle (no quest check, no combat sorties, no PvP, no incoming expeditions)
* When kcauto-kai is in the middle of combat &mdash; specifically post-formation select and pre-night battle select/results screen; during this window you cannot interact with the game much since it is already in the middle of combat but you can interact with your machine as much as you need until the night battle select or results screen becomes visible. You can buy additional time by occluding or hiding the game screen until you want the script to resume

## General Usage Questions

#### &#8226; How do I run kcauto-kai?

Assuming everything is installed correctly, refer to the last step in the [Installation steps](https://github.com/mrmin123/kcauto-kai/wiki/Compatibility-and-Installation#installation). If you're really lost, use the [RunCmd tab](https://mrmin123.github.io/kcauto-kai/#runcmd) of the web interface to help generate the command.

#### &#8226; How do I stop kcauto-kai when it's running?

In most consoles and command prompts, pressing `ctrl`+`c` will stop the current running task.

#### &#8226; I get frequent catbombs while using kcauto-kai, what do I do?
You probably botted too much and too aggressively and triggered the game's bot protection. Stop playing for a while and use the `ScheduledSleep` functionality when you do.

## Problems running kcauto-kai

kcauto-kai is considered stable at this point. Issues starting kcauto-kai typically has to do with your environment or setup.

#### &#8226; kcauto-kai doesn't start and I don't know why

Please read the console output. It typically tells you the fix or at least why it is failing (see below).

#### &#8226; kcauto-kai starts, but I immediately get an `AttributeError` or `FindFailed` error

Specific errors:

* `AttributeError: 'NoneType' object has no attribute 'mouseMove'` or
* `FindFailed` error looking for `kc_reference_point.png`)

99% of the time this error is due to a scaling issue in your browser/viewer or operating system. Set your browser/viewer scaling to 100% (1x) and your operating system scaling/DPI to 100% (1x) and try again. The Kantai Collection game screen should be 800 pixels wide and 640 pixels tall. You can verify this by taking a screenshot. Different game screen dimensions or scaling is not compatible with kcauto-kai and will cause it to fail on startup.

#### &#8226; kcauto-kai starts, but I immediately get a `SyntaxError`

Specific error:

* `SyntaxError ( "mismatched input 'as' expecting COLON", )`

Update Sikuli and/or Jython. Make sure to install Jython 2.7 or above. Lower versions will cause the above error.

#### &#8226; Sikuli won't install properly

This is not a kcauto-kai issue and will not be addressed here. Please refer to the Sikuli docs and/or issue board.