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
RNAlertController *alert = [[RNAlertController alloc] initWithTitle:@"Message" message:@"Server time out"];
[alert addOkButton];
[alert presentOn:nil completion:nil];
```

### 2. Two buttons
#### Swift
```swift
RNAlertController(title: "Message", message: "Server time out")
    .addOkButton()
    .addCancelButton()
    .present()
```
#### Objective-C
```objc
RNAlertController *alert = [[RNAlertController alloc] initWithTitle:@"Message" message:@"Server time out"];
[alert addOkButton];
[alert addCancelButton];
[alert presentOn:nil completion:nil];
```

### 3. Buttons with actions and styles
#### Swift
```swift
RNAlertController(title: "Message", message: "Server time out")
    .addButton(title: "OK", type: .default) { [weak self] in
        self?.doSomething()
    }
    .addButton(title: "Cancel", type: .cancel, action: nil)
    .present()
```
#### Objective-C
```objc
RNAlertController *alert = [[RNAlertController alloc] initWithTitle:@"Message" message:@"Server time out"];
[alert addButtonWithTitle:@"OK", type: AlertButtonTypeDefault action:^{
    [self doSomething];
}];
[alert addButtonWithTitle:@"Cancel", type: AlertButtonTypeCancel action:nil];
[alert presentOn:nil completion:nil];
```

For more usage and customization see related wikis.