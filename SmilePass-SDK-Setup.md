There are 2 ways for setting up SmilePass SDK in your project -

**CocoaPods**

1. If you are not yet using Cocoapods in your project, first run `sudo gem install cocoapods` followed by `pod init`. (For further information on installing Cocoapods, [Click here](https://cocoapods.org/))

2. Add the following to your Podfile (inside the target section):

   `pod 'SmilePass'`

3. Run `pod install`.

You can now call SmilePass initialization method to either verify an existing user, or enrol a new one.

