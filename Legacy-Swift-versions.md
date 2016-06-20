Use the following setup instructions for the previous versions of the library if you use an older version of Swift.

## Swift 2.2

*Library version / git tag:* 1.2.3

**Add source (iOS 8+)**

Simply add [CosmosDistrib.swift](https://github.com/marketplacer/Cosmos/blob/1.2.3/Distrib/CosmosDistrib.swift) file into your Xcode project.

**Setup with Carthage (iOS 8+)**

Alternatively, add `github "marketplacer/Cosmos" ~> 1.2` to your Cartfile and run `carthage update`.

**Setup with CocoaPods (iOS 8+)**

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    target 'Your target name'
    pod 'Cosmos', '~> 1.2'


## Swift 1.2

*Branch:* swift-1

**Add source (iOS 7+)**

Simply add [CosmosDistrib.swift](https://github.com/marketplacer/Cosmos/blob/swift-1/Distrib/CosmosDistrib.swift) file into your Xcode project.

**Setup with Carthage (iOS 8+)**

Alternatively, add `github "marketplacer/Cosmos" "swift-1"` to your Cartfile and run `carthage update`.

**Setup with CocoaPods (iOS 8+)**

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    pod 'Cosmos', :git => 'https://github.com/marketplacer/Cosmos.git', :branch => 'swift-1'
