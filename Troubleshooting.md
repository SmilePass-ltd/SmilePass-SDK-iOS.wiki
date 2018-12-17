# Troubleshooting

### Issue by adding SmilePass SDK manually

The recommended way of using `SmilePass` SDK is through _cocoapods_, but if you are adding this framework manually there may be chances you will get below error

    `dyld: Library not loaded: @rpath/SmilePass.framework/SmilePass
        Referenced from: /Users/......
        Reason: image not found`

Reasons - 

- Make sure you have added `SmilePass.framework` in embedded binaries of your target's settings.
- Add AFNetworking.framework file in your project not the all the files of AFNetworking.