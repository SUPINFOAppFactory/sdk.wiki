# `buildfire.appearance`
Use this property to modify the appearance of the plugin and sometimes the surrounding platform

### `buildfire.appearance.setHeaderVisibility(value)`

Use this to hide and show the Header in the Control Panel - Control section. Use this in your control content, 
![Header](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/header.png)

*arguments*
* `value` (bool) 'true'/'false'
*example*
`buildfire.appearance.setHeaderVisibility(false);`

***

### `buildfire.appearance.titlebar.show()`

Use this to force showing the title bar on the app emulator or the mobile app. this function only works inside the widget.

### `buildfire.appearance.titlebar.hide()`

Use this to force hiding the title bar on the app emulator or the mobile app. this function only works inside the widget.