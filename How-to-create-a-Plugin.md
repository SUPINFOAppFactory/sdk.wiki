# Plugins


**FIRST READ** [How to setup your development environment](https://github.com/SUPINFOAppFactory/sdk/wiki/How-to-setup-your-development-environment)

* [Video tutorial here](https://www.youtube.com/watch?v=lrMGlEA9ynM&list=PLwtaFxpz5rWw_FQWZRGsBuP117_kGaGuw&index=1) 

***

### Plugins
Plugins are **components** that are added to an AppFactory app (http://www.supinfoappfactory.com) to **add additional functionality to the platform.**

Plugins are written in **HTML and JavaScript** with a **few restrictions**:
* Plugin files must be written within the __required folder structure__, so that the system can identify and import it correctly
* Plugin HTML files must be styled with __bootstrap__ (http://getbootstrap.com) so that your pages will be styled with theme that the app owner has chosen
* Plugin HTML files must import __`buildfire.js` in the header__ of the document in order to access the platform, context and device

***

### Plugin Structure
![file system](https://dl.dropboxusercontent.com/s/b24vawzz1jrsz2o/plugin%20structure.png?dl=0)

***

### **Plugins consists of four major components:**
1.  **the Config** (`plugin.json`)
2.  **the Control**
  * Context
  * Design
  * Settings
3.  **the Widget**
4.  **The Resources** 
  * **Note** :This folder is only for the **default widget icon and default widget image.** You can replace those two files if you need by overriding the default widget image and default icon image. **Don't add any other files in this folder, any dependencies in this folder WILL NOT be carried over to the app.**

***
### `plugin.json`
### 1. the Config (`plugin.json`)
The configuration of each plugin is placed in a file on the root of the plugin called __`plugin.json`__. This `JSON` file consists of all the settings the plugin requires

***
### `index.html`
### 2. the Control (folder)
The **Control** is the part of the code that is added to the App Control Panel to help configure your plugin
the control has 3 sections/sub folder *each of which have their own `index.html` start page*:
* content
* design
* settings

***
### `index.html`
### 3. the Widget (folder)
The **Widget** is the part that is rendered on the device. It **consumes the configuration** made from the control and displays the output.

There can be an optional **.images** folder in your plugin where you can save all the static images that you need on widget side like placeholders. This folder contains a **.nomedia** file which prevents those images from showing up on phone's gallery.

***
### `image.png/icon.png`
### 4. the Resources (folder)
The **Resources** is the **default images** which will be used for your **widget**.
* `image.png`: this image file will be used as a **default image** for your widget which will appear when App Owners install your plugin in their plugin Manager .

* `icon.png`: this **image file** will be used as a **default icon** for your widget which will appear as an icon for the **widget on the emulator and the actual device**.

 * **Note**: This folder is only for default widget icon and default widget image. You can replace those two files if you need to override the default widget image and default icon image. **Don't add any other files in this folder, any dependencies in this folder WILL NOT be carried over to the app.**

![Control Panel](https://dl.dropboxusercontent.com/s/3x284a9g2aoetw0/ControlPanelAppFact.png?dl=0)

#### So where do I put my resources and assets?
You can place your resources and assets like javascript files, images, css files ...etc in the same folder and the `widget` or `control`. You can also add them into subfolders as you would a web project. One important note is to reference the assets through a **relative path** and not absolute path since they will be moved around. 

**Note:** you cannot share resources between the `control` and `widget` since they will live in to different environments and will be separated outside of the Control Panel

## Watch [How to create a plugin tutorial](https://www.youtube.com/watch?v=lrMGlEA9ynM&list=PLwtaFxpz5rWw_FQWZRGsBuP117_kGaGuw&index=1)