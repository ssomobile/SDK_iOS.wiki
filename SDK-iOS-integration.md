# **SDK description** #

SDK is iOS framework with closed source code, written in swift.

User has to be logged in from every application (using login dialog) get free applications content.

# **SDK installation** #

### **With cocoapods** ###
[Cocoapods will be added later]

### **Install SDK manually** ###

- Download SSOMobile.framework
- Copy SSOMobile.framework to your project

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
func showStoreFront(completion: @escaping (String, NSError?) -> Swift.Void)
```

In the completions

# **Login to SSO system** #
Login button is part of Store front dialog. You don't need to use any callback to show login dialog. When user becomes logged in, button automatically will be updated and reflect the fact that user is already logged in into SSO system


# **Getting available content** #
```
SDK.getAvailableContent(completion: ([String], Error?) -> Void)
```
Return value: Array of inapp IDs for current application 

# **Showing promoted apps** #
```
SDK.showPromotedApps(completion: (Error?) -> Void)
```
That will show dialog with list of promoted applications (Icon + app name + some other info). If user clicks on list item, he will be redirected to Appstore page of corresponding application.


# **Showing free content of other apps** #
```
SDK.showPromotedContent(completion: (Error?) -> Void)
```
That will show dialog with list of applications with free content (Icon + app name + some other info). If user clicks on list item, he will be redirected to Appstore page of corresponding application.


# **Purchase process tracking** #


**!!! It is very important to report purchases to SSO because all content from campaigns is provided basing on this information !!!
**

Call this when you start purchase process
```
SDK.onPurchaseStarted(purchaseId: String)
```

Call this is your purchase has been failed
```
SDK.onPurchaseFailed(purchaseId: String)
```

Call this is your purchase has been cancelled
```
SDK.onPurchaseCanceled(purchaseId: String)
```

Call this is your purchase has been finished successfully
```
SDK.onPurchaseSuccess(purchaseId: String)
```


# **Errors description** #