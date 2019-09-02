A quick rundown of the basic usages of `RNAlertController`.

### 1. Simplest of them all

#### Swift
```swift
RNAlertController(title: "Message", message: "Server time out")
    .addOkButton()
    .present()
```
#### Objective-C
```objc
RNAlertController *alert = [[RNAlertController alloc] initWithTitle:@"Message"
                                                            message:@"Server time out"];
[alert addOkButton];
[alert presentOn:nil completion:nil];
```