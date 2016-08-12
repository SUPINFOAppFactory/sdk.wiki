# `buildfire.appearance`
Use this property to modify the appearance of the plugin and sometimes the surrounding platform

### `buildfire.appearance.setHeaderVisibility(value)`

Use this to hide and show the Header in the Control Panel - Control section. Use this in your control content, 
![Header](https://dl.dropboxusercontent.com/s/nz8frkt96a2uquu/appearanceHeader.png?dl=0)

*arguments*
* `value` (bool) 'true'/'false'
*example*
`buildfire.appearance.setHeaderVisibility(false);`

***

### `buildfire.appearance.titlebar.show()`

Use this to force showing the title bar on the app emulator or the mobile app. this function only works inside the widget.

### `buildfire.appearance.titlebar.hide()`

Use this to force hiding the title bar on the app emulator or the mobile app. this function only works inside the widget.