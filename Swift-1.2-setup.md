Cosmos is written in Swift 2.0 and requires Xcode 7. Here is how to setup the previous version that is compatible with Xcode 6 projects.

Note that in Xcode 6 it may not be possible to change the settings of the cosmos view in the Storyboard, please do it from code instead.

**Add source (iOS 7+)**

Simply add [CosmosDistrib.swift](https://github.com/exchangegroup/Cosmos/blob/swift-1/Distrib/CosmosDistrib.swift) file into your Xcode project.

**Setup with Carthage (iOS 8+)**

Alternatively, add `github "exchangegroup/Cosmos" "swift-1"` to your Cartfile and run `carthage update`.

**Setup with CocoaPods (iOS 8+)**

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    pod 'Cosmos', :git => 'https://github.com/exchangegroup/Cosmos.git', :branch => 'swift-1'