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