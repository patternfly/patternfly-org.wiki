1. Install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).

1. In the Terminal, type `xcode-select --install`.

1. The output on Command Line will be: `xcode-select: note: install requested for command line developer tools`.

1. A dialogue box should appear to confirm your installation. Click **install**.

1. To verify that you have installed Xcode Command Line Tools properly, type `xcode-select -p`.

1. It should output: `/Applications/Xcode.app/Contents/Developer`(El Capitan) or `/Library/Developer/CommandLineTools`(Yosemite).

1. If you do not already have it, [download the GitHub Desktop app](https://desktop.github.com) and sign into it (you may need to create an account if you don't already have one).

1. Navigate to the [patternfly-toolkit page](https://github.com/patternfly/patternfly-toolkit).

1. Just to the left of the "Download Zip" button, **click the button with a picture of a screen with a down arrow.** Its tooltip says "Save patternfly/patternfly-toolkit to your computer and use it in GitHub Desktop." The GitHub Desktop app should open.

1. Click the **Clone** button that appears in the GitHub Desktop app and make note of the location you save to.

1. Open Terminal and type `cd [path-to-wherever-you-saved-patternfly-toolkit-in-the-previous-step]`

1. Return to the patternfly-toolkit page and follow the [Development Setup](https://github.com/patternfly/patternfly-toolkit#development-setup) instructions.
   
   Notes:
    * All the commands listed in the [Development Setup](https://github.com/patternfly/patternfly-toolkit#development-setup) instructions should be run from the existing Terminal window you previously opened.
    * You **do not** need to install Ruby as it is already installed.
    * Prefix all `npm` and `gem` commands with `sudo` (e.g., `sudo npm install -g bower`).