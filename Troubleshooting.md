# Troubleshooting

### Issue by adding SmilePass SDK manually

If you are adding SmilePass SDK manually and if you have not added AFNetworking framework properly then you will get an error like this 

    `dyld: Library not loaded: @rpath/SmilePass.framework/SmilePass**
        Referenced from: /Users/......
        Reason: image not found`

Solution - 

The recommended way of using `SmilePass` SDK is through _cocoapods_, but if you are adding this framework manually then add `AFNetworking.framework` file in your project not the files of AFNetworking.