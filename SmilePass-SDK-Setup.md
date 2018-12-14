# Get Started
***

This guide is a quick start to add SmilePass biometric verification to Xcode Project.

# Prerequisites
***

## SmilePass API key

Your application needs an API key to access the features of SmilePass SDK. You can use it with any of your applications that use SmilePass Mobile SDKs and Cloud APIs. It supports an unlimited number of users. To get API KEY, [Contact](https://smile-pass.com/contact) SmilePass

# Add SmilePass to your app
***

There are 2 ways for setting up SmilePass SDK in your project -

**CocoaPods**

1. If you are not yet using Cocoapods in your project, first run `sudo gem install cocoapods` followed by `pod init`. (For further information on installing Cocoapods, [Click here](https://cocoapods.org/))

2. Add the following to your Podfile (inside the target section):

   `pod 'SmilePass'`

3. Run `pod install`.

You can now call SmilePass initialization method to either verify an existing user, or enrol a new one.

**Manual**

1. Download `SmilePass.framework` from this repo.

2. Add `SmilePass.framework` in your project's Frameworks.

3. Make sure `SmilePass.framework` is added into _Embedded binaries_ in your target's settings.

4. `SmilePass.framework` is using [AFNetworking](https://github.com/AFNetworking/AFNetworking) for API calling, so in case if your are adding this framework manually, make sure `AFNetworking.framework` is also added in your project (either manually or through cocoapodspods).