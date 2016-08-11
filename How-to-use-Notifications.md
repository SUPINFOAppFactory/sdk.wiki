#Notifications
**Notifications** is used to serve the notifications in the app. App Notifications are short form of messages you can send to people using your app to reengage them. They are one of the most **effective ways to communicate** important events, invites or also actions people need to take. The app owner can use app notifications to send these messages to people who have authorized the notification in your app. This article **goes through the steps** for using notifications in your plugin.

***

##How to use notifications
You need to use buildfire:

### **`         var options={};`**
###  	 **`buildfire.notifications.alert(options, callback);`**

***

##Methods:	

### **`buildfire.notifications.alert(options, callback)`**

_options_:

* `message`: Dialog message. (String)

* `title`: Dialog title. (String) (Optional, defaults to Alert)

* `buttonName`: Button name. (String) (Optional, defaults to OK)


### **`buildfire.notifications.confirm(options, callback)`**
_options_:

* `message`: Dialog message. (String)

* `title`: Dialog title. (String) (Optional, defaults to Confirm)

* `buttonLabels`: Array of strings specifying button labels. (Array) (Optional, defaults to [OK,Cancel])


### **`buildfire.notifications.prompt(options, callback)`**

_options_:

* `message`: Dialog message. (String)

* `title`: Dialog title (String) (Optional, defaults to Prompt)

* `buttonLabels`: Array of strings specifying button labels (Array) (Optional, defaults to ["OK","Cancel"])

* `defaultTex`t: Default textbox input value (String) (Optional, Default: empty string)


### **`buildfire.notifications.beep(options, callback)`**

_options_:

* `times`: The number of times to repeat the beep. (Number)


### **` buildfire.notifications.vibrate(options, callback)`**

_options_:

* `milliseconds`: Milliseconds to vibrate the device, where 1000 milliseconds equals 1 second. (Number).