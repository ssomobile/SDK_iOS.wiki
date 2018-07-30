# **SDK description** #

SDK is iOS framework with closed source code, written in swift.

User has to be logged in from every application (using login dialog) get free applications content.

# **SDK installation** #

### **With cocoapods** ###
[Cocoapods will be added later]

### **Install SDK manually** ###

Please, do not use this version of SDK to release app to App Store because it is "fat" binary and simulator architectures should be omitted before store release!

- Download [latest version of SSOMobile.framework](https://github.com/ssomobile/SDK_iOS)
- Copy SSOMobile.framework to your project

![](https://github.com/ssomobile/SSOWikiData/blob/master/images/ios_project_tree_1.png?raw=true)

# **SDK common considerations** #
To call any function please use "shared" property for SSO.

```
SSO.shared
```

# **SDK initialization** #
Publisher Key should be copied from publisher console settings.

To activate SSO please call from your AppDelegate 
```
func activate(apiKey: String, completion: ((NSError?) -> Swift.Void)?)
```

# **SDK logging system** #
You may configure debug output to console. To configure please call. Console logging is enabled by default.
```
func enableConsoleLogging(_ enabled: Bool)
```

# **Using custom font in dialogs** #
You may use any custom font for all dialogs that are shown by SSO. To configure font please use "font" property
```
var font: UIFont?
```
If you will not setup any custom font, than default OS font will be used when displaying dialogs.

**Note:** Custom font configuration is not available for Login, Log out, Sign up and Terms of conditions dialogs

# **Showing Store front dialog** #
"Store front" dialog is a dialog for selecting in apps for the application. 
Store front should be configured in web console. Please read page how to configure store front.
```
func showStoreFront(completion: @escaping (String, NSError?) -> Void)
```

In the completion block passed ID for selected inapp purchase. 
Besides that there is a group of hardcoded values:

- _"Restore"_ - It means that user pressed "Restore" button
- _"RedeemCode"_ - It means that user pressed "Redeem coupon" button
- _"OnTimer"_ - It means that timeout period is expired and dialog was closed
- _"OnClosePressed"_ - It means that user just pressed "Close" button without any selection

# **Showing Coupon front dialog** #
"Coupon front" dialog is a dialog for entering coupon code for the application. 
Appearance of Coupon front should be configured in web console. And also corresponding campaign should be configured. Please read page how to configure coupon front.
```
func showCouponFront(completion: @escaping (Bool?, Date?, NSError?) -> Void)
```
In the completion block passed following values:
- _"isValid"_ - Indicates if entered code valid or not. If the value is nil it means that dialog was just closed without any error.
- _"validUntil"_ - Returns end valid date for coupon
- _"error"_ - Error in case of error

# **Showing custom dialog messages** #
SSO uses main window to show it's content. That is why SSO dialogs system should be used.
```
func showDialog(message: String, buttonTitles: [String], completion: ((String) -> Void)?)
```
In the completion block selected pressed button text is passed

# **Login to SSO system** #
Login button is part of Store front dialog. You don't need to use any callback to show login dialog. When user becomes logged in, "Login" button automatically will be updated and reflect the fact that user is already logged in into SSO system


# **Getting available content** #
```
func getAvailableContent(completion: @escaping ([SSOMobile.AvailableContentItem], NSError?) -> Swift.Void)
where 
struct AvailableContentItem {
    var inappId: String
    var validUntil: Date
}
```
Return value: Array of inapp IDs with valid dates for current application 

# **Purchase process tracking** #

**It is very important to report purchases from SDKs to SSO because all content from campaigns is provided basing on this information !**

Every function should be called during implementation of purchase process

When you start purchase process call
```
func onPurchaseStarted(purchaseId: String, completion: ((NSError?) -> Swift.Void)?)
```

When your purchase has been failed call
```
func onPurchaseFailed(purchaseId: String, completion: ((NSError?) -> Swift.Void)?)
```

When your purchase has been cancelled call
```
func onPurchaseCanceled(purchaseId: String, completion: ((NSError?) -> Swift.Void)?)
```

When purchase has been finished successfully call
```
func onPurchaseSucceeded(purchaseId: String, validUntil: Date, completion: ((NSError?) -> Swift.Void)?)
```


# **Errors description** #
In most of completion handlers passed error variable which will have a value in case of error occurrence