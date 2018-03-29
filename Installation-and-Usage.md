# Compatibility

All browsers, viewers, and operating systems are compatible as long as the entirety of the Kancolle game window is visible at 100% scale (including OS-level scaling).

# Installation and Usage

1. Install [Java JRE 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
    * On Unix systems use `apt-get install openjdk-8-jdk wmctrl xdotool tesseract-ocr libopencv-core2.4v5` (or your distribution's equivalent)
2. Install the latest [SikuliX Nightly](https://raiman.github.io/SikuliX1/nightly.html) with option 1 (Pack 1) selected
3. Download kcauto-kai either by downloading the repo or cloning it
4. Set up kcauto-kai's config file using the [web interface](https://mrmin123.github.io/kcauto-kai/), or by opening the local copy of `docs/index.html` in a browser, or by modifying the `config.ini` file directly
5. Run Kantai Collection in your favorite browser or viewer
6. Run kcauto-kai using the command `java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kcauto-kai>/kcauto-kai.sikuli` (replacing `<path_to_sikuli>` and `<path_to_kcauto-kai>` with the correct directories for your installs); you can also use the [RunCmd tab](https://mrmin123.github.io/kcauto-kai/#runcmd) of the web interface to help generate the command

If you have issues installing or getting kcauto-kai to run, please refer to the [FAQ](mrmin123/kcauto-kai/wiki/FAQ) before opening an issue ticket.

# Tips and Tricks

* You can create a batch/bash file or alias to launch kcauto-kai with ease
    * For Windows: 
        ```
        @ECHO off
        java -jar <path_to_sikuli>\sikulix.jar -r <path_to_kcauto_kai>\kcauto-kai.sikuli
        ```
        Save the file as <filename>.bat in your favorite space (I prefer desktop/KCV folder for easy access).

    * For Linux (method 1):
        ```
        #!/bin/bash
        java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kcauto_kai>/kcauto-kai.sikuli
        ```
        Save the file as <filename>.sh in your favorite space. Open terminal, open the bash file location, and run: `chmod u+x <filename>.sh` (allows for double-click and execution of the script).

    * For Linux (method 2): You can create an alias for the command in your `.bashrc` file or its equivalent like so:
        ```
        alias kcak='java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kcauto_kai>/kcauto-kai.sikuli'
        ```
        Just run the alias `kcak` from any terminal window (works best if the above paths are absolute paths) to run!
* If you have multiple config files to switch between, you can use the `cfg` parameter to run kcauto-kai with a config file not named `config.ini`: `java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kcauto_kai>/kcauto-kai.sikuli -- cfg <cfg_file_name>`
* If you created a new asset and want to check if it works, or if you want to debug a `FindFailed` error, use the `debug` parameter to run kcauto-kai in a special `findAll` mode, which finds all matches of the specified asset in the specified window before exiting: `java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kcauto_kai>/kcauto-kai.sikuli -- debug <window_name> <name_of_asset> <similarity:optional>`
* If kcauto-kai is crashing a lot, please run the script with the debug option `-d 3` to help find the error: `java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kcauto_kai>\kcauto-kai.sikuli -d 3`. This more-detailed log also helps with debugging when opening a new issue.