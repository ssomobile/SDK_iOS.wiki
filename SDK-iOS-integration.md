# **SDK description** #

SDK is a library...
Written in swift.

User has to be logged in from every application (using login dialog) to get appropriate tracking of purchase process and get free or bundled purchase content.

# **SDK installation** #

### **With cocoapods** ###
SDK can be installed using cocoapods.
[This is how to setup SDK via cocoapods]

### **Install SDK manually** ###

[This is how to setup SDK manually]

# **SDK initialization** #
Publisher Key and Check ID should be copied from publisher console settings
```
SDK.init(publisherKey:String, checkId: String, completion: ((Error?) -> Void)?)
```

# **SDK logging system** #
SSO can output text to console
```
SDK.enableConsoleLogging(_ enabled: Bool)
```


# **User login** #
SDK will check if the user is already logged in
```
SDK.isLoggedIn() -> Bool
```
SDK will automatically show login dialog
```
SDK.login(completion: (Error?) -> Void)
```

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