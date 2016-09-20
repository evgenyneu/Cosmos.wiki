This is how to set and read Cosmos settings in Objective-C apps.

1. Add [CosmosSettingsObjCBridge.swift](https://github.com/marketplacer/Cosmos/blob/master/Demo/CosmosSettingsObjCBridge.swift) to your project and extend it to suit your needs.
1. Import swift code in your Objective-C file: `#import "YOUR_PRODUCT_MODULE_NAME-Swift.h"`
1. Access Cosmos view settings from Objective-C code:

```ObjC
- (void)viewDidLoad {
    [super viewDidLoad];
  
    [CosmosSettingsObjCBridge setStarSize:30 inCosmosView:self.cosmosView];
    [CosmosSettingsObjCBridge setFillMode: 0 inCosmosView: self.cosmosView];
    [CosmosSettingsObjCBridge setFilledColor: [UIColor redColor] inCosmosView:self.cosmosView];
    [CosmosSettingsObjCBridge setUpdateOnTouch: NO inCosmosView:self.cosmosView];
}
```