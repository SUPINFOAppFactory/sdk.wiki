# Plugin.JSON
 
This file is meant to configure the related preferences for your plugin.

***

## How to fill in `plugin.json`

### Config File Elements: 

* `author` (**required**) : the developer/author's name for the plugin.

    _example_ : 

   ` "author":"Harry Potter" ` 

* `pluginName` (**required**) : the name for the plugin.

   _example_ : 

   ` "pluginName":"Event Calendar" `

* `pluginDescription` (**required**) : a short and meaningful description for your plugin .

   _example_ : 

   ` "pluginDescription":"This is a simple Event Calendar plugin" `

* `supportEmail` (**required**) : the support email for the plugin which will be used by App Owners for reporting bugs or suggestions.

   _example_ : 

   ` "supportEmail":"support@buildfire.com" `

* `control` (**required**) : this element will be used to enable/disable the plugin major components which is   **Control, Design, Settings**

   _example_ : 

  ```
    "control":{
    "content":{
      "enabled":true
    }
    , "design":{
      "enabled":true
    }
    , "settings":{
      "enabled":false
    }
  }
```

* `widget` (**not required**) : this element will be used to show/hide the emulator on the BuildFire control panel and make your plugin controller full width when your plugin gets loaded on the control panel .
   

   _example_ : 

  ```
     "widget":{
      "enabled": false or true / default : true
    }
  ```


* `features`: the supported features for your plugin.

   _example_ : 

   ` "features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}] `

* `languages`: the supported languages for your plugin

   _example_ : 

   ` "languages" : ["en" , "fr"] `
  * _Note_ : you **must use** the abbreviation for the language.

* `enableOfflineSupport`: this element will be used to specify whether the plugin on the mobile device side supports working offline (without an internet connection) or does the plugin not support this feature. An example is if your plugin pulls content from third party server, it will work on offline mode.

   _example_ : 

   ` "enableOfflineSupport" : true `
  * _Note_ : Datastore operations are supported in both online and offline mode.


## Here is a full example for plugin.json file : 

	{
	  "author":"Harry Poter"
	  ,"pluginName":"Event Calendar "
	  ,"pluginDescription":"This is a simple Event Calendar"
	  ,"supportEmail":"support@buildfire.com"
	  ,"control":{
		"content":{
		  "enabled":true
		}
		, "design":{
		  "enabled":true
		}
		, "settings":{
		  "enabled":false
		}
	  },
	  "features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}],
	  "languages" : ["en" , "fr"],
	  "enableOfflineSupport": true
	}
