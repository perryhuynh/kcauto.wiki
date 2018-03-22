## General Questions

#### Can I get banned from Kantai Collection by using this tool?

Yes. It really depends on how you use it, but I make no guarantees either way. Please refer to the first section of the disclaimer in the README on the [main page of the repo](https://github.com/mrmin123/kcauto-kai).

#### Is it possible that I can lose a ship by using this tool?

Yes. Highly unlikely, but I make no guarantees either way. Please refer to the second section of the disclaimer in the README on the [main page of the repo](https://github.com/mrmin123/kcauto-kai).

#### Can I do other stuff on my machine while using kcauto-kai?

Not without additional work. The tooling used by kcauto-kai works by taking control of the mouse and keyboard, meaning that most of the time, trying to use your machine while kcauto-kai operates will interfere with its automation process. The safe times to 'interfere' is when kcauto-kai is in sleep mode, or in the middle of combat (post-formation select, and pre-night battle select/results screen).

## Usage Questions

#### How do I get kcauto-kai to run?

Assuming everything is installed correctly, refer to the last step in the [Installation steps](https://github.com/mrmin123/kcauto-kai/wiki/Compatibility-and-Installation#installation). If you're really lost, use the [RunCmd tab](https://mrmin123.github.io/kcauto-kai/#runcmd) of the web interface to help generate the command.

#### How do I stop kcauto-kai when it's running?

In most consoles and command prompts, pressing `ctrl`+`c` will stop the current running task.

#### kcauto-kai starts, but it immediately errors out (`AttributeError: 'NoneType' object has no attribute 'mouseMove'` or `FindFailed` error looking for `kc_reference_point.png`)

99% of the time this error is due to a scaling issue in your browser/viewer or operating system. When you take a screen capture of Kantai Collection, it should be 800 pixels wide and 640 pixels tall. Anything else will cause kcauto-kai to fail on startup. Please bring your browser/viewer scaling to 100% (1x) and your operating system scaling/DPI to 100% (1x) and try again.

#### I get frequent catbombs while using kcauto-kai!
You probably botted too much and too aggressively and triggered the game's bot protection. Stop playing for a while and use the `ScheduledSleep` functionality when you do.