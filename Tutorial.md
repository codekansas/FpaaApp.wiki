## Quick Start

### Installation
1. Download and install the most recent version of [Android Studio](https://developer.android.com/studio/index.html) for your platform
 - While downloading, make sure to download the relevant SDKs for Lollipop and Marshmallow
2. Make sure `git` is available on your platform.
 - Ubuntu: `sudo apt-get install git`
 - Mac: `sudo easy_install git`
 - [Windows](https://git-scm.com/download/win)
3. [Enable developer mode on your device](http://www.syncios.com/blog/enable-developer-optionsusb-debugging-mode-on-devices-with-android-4-2-jelly-bean/). This is necessary in order to run the app on your tablet. See [instructions below](#troubleshooting) for how to enable on the Nexus 7.

### Download the Repository
1. In the command line, clone this project into the desired directory: `cd /your/directory/; git clone https://github.com/codekansas/FpaaApp`
2. In Android Studios, select `Open an existing Android Studio project` and choose the `demo` directory inside the cloned project.
3. The project can now be run by selecting `Run > Run 'app'` or by clicking the green arrow at the top.
 - If an Android device is connected, it will be launched. Alternatively, the project can be run in an emulator, but USB connection is not supported.

### Configuring for your FPAA
1. If not visible, click the `1: Project` tab on the bar on the left side of the screen. Select the Android view (if not selected). Open `app > java > hasler.fpaaapp > utils > Configuration.java`
2. The values of `DAC_ADC_LOCATION` and `LPF_LOCATION` refer to the locations on the web where the configuration files for your particular board can be found. Create your own configuration files and upload the zipped files somewhere on the web (I am using Github), then change these values to point to your files.
3. When you next build the project and run on your Android device, the programming files for your board will be downloaded from the location you specified, then programmed accordingly.

### Troubleshooting
- Make sure that you downloaded the correct SDK for Lollipop or Marshmallow: `SDK Manager > Select all downloaded > Apply` then reopen the project to make changes.
- To enable developer options on the Nexus 7:
  - Go to the settings menu, and scroll down to "About phone." Tap it.
  - Scroll down to the bottom again, where you see "Build number."
  - Tap it seven (7) times.
- Make sure the FpaaApp has the required permission to store data. For this go to `Settings > Apps > FpaaApp > Permissions (Storage)`

## Running your own Programs

The `DAC ADC` and `LPF` programs are run by the `views/DACADCView.java` and `views/LPFView.java` files respectively. Inspect these files to see what they are doing. They are broken up into several parts:

1. `getDataButton.setOnClickListener` is run when the `getDataButton` is clicked
2. `programDesignButton.setOnClickListener` is run when the `programDesignButton` is clicked
 - The `doInBackground` method of the thread that is created specifies what files are programmed. Right now this code is specific for each design. In the future, it will consult the `target_list` file to determine what to run, but users can manually consult the `target_list` file to determine which files should be programmed.
3. There are other methods specifically used for graphing (`plot`, `plotSeries`, `linspace`)