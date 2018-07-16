## Install Tooling
```brew install npm
brew install yarn```

Clone down the repo:
* `git clone https://github.com/fallguy/hp_native.git`

Go into the root directory:
* `cd hp_native`

Install yarn (if you don't already have it):
* `yarn install`

Initialize the aws backend:
* `awsmobile init b7429004-6cdf-4f46-a3d2-a59bdb134c1e `

[Follow the commands in your terminal]

If aws-export.js is located in your root directory:
* `mv aws-export.js src/`

Start the project:
* `yarn start`

**Android:**

1. Download the Expo app
2. With Expo, scan the QSR code from your terminal.

The application should appear on your mobile device.

**iOS:**
1. Download Xcode (if you don't have it): https://developer.apple.com/xcode/
2. Open Xcode.
3. From the top nav, go into `Preferences` -> `Locations` -> `Command Line Tools`. Set your own version of Xcode.
4. In the terminal, press `i`.

The application should appear on your mobile device simulator.