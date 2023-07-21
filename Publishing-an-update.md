When publishing an update to iOS. You need to do the following things:

1. Make sure to update the `X-FanMaker-SDK-Version` to the appropriate build number in `Sources/FanMaker/FanMakerSDKWebView.swift`
2. Make sure to update the `X-FanMaker-SDK-Version` to the appropriate build number in `Sources/Fanmaker/Http/FanMakerSDKHttpRequest.swift`
3. Push all relevant code to Github
4. Create a new release
4a. Make sure that you create a new release tag that matches the build number set in steps 1 & 2
4b. Title the release with the build number that matches the build number set in steps 1, 2, & 4a
4c. Add a description to the release detailing what changed or any relevant config updates a client needs to modify
5. Publish the release