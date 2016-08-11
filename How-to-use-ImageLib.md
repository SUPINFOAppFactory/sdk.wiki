# Description
Image library is used **to store and manipulate images on the BuildFire image server.** This article goes through the steps for using Image Lib in your plugin.

There are 3 ways you can access your Image Library images:

1. Directly. When an image is selected from the image lib you are given a url that allows you to access the image directly from the image server
2. CDN. When you pass the image lib url to the `buildfire.imagelib` framework for resizing or cropping the framework redirects you to a cached version of the manipulated image for speed. However, this still requires an internet connection
3. (DEPRECATED) Locally. When you pass the image lib url to the `buildfire.imagelib.local` framework for resizing or cropping. The buildfire.js then checks if the image is available locally. If so, it will then serve the image from the local file system for speed and offline more. If not found, then will revert back to the CDN.

The level of complexity of implementation increases from 1 to 3 how ever the  performance increases with each step.

### `buildfire.imageLib.showDialog(options, callback);`
This builtin dialog helps the user upload, reuse and manage his images. To open image Lib, you need to use buildfire.

*arguments*
* `options`
    * `showIcons` {bool}: Specifies if you want to show the “icons” tab (Default: true)
    * `showFiles` {bool}: Specifies if you want to show the “my files” tab (Default: true)
    * `multiSelect` {bool}: allows the user to choose multiple icons and multiple files (Default: true)

* `callback` it’s a callback function for the selected icons and files.
	the result will be in this format

	`{selectedFiles:[url1,url2,...], selectedIcons:[icon1, icon2,...]`}


*example*
```
	var options = { };
	var callback=function(error,result){
		//do your magic...
	};

	buildfire.imageLib.showDialog(options, callback);
```

*sample*

 `sdk/plugins/examplePlugin/control/content/index.html`

***

**Image 1:** Shows a button called **“Open Image Lib,”** this button will call the following code to show the image Library:
```
       buildfire.imageLib.showDialog({showIcons: false, multiSelection: false}, 
		function (error, result) {
                	if (result && result.selectedFiles && result.selectedFiles.length > 0) {
                    	$scope.data.content.bgURL = result.selectedFiles[0];
                    	$scope.$apply();
                }
            });
```





**Image 1**

![](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/imageLibExamplePlugin.png)

***
	
**Image 2:** Once **“Open ImageLib”** is clicked, a pop up page will open to your **“Media Gallery.”** Here the user can _select_ ( when you click on file it has a blue box around image or icon chosen), _add_ (by clicking “import new files”) and _delete files_ (once your cursor is above the file you can choose to delete). Once the app owner is done selecting a file, he will then click **“insert selection.”** Insert selection will then call the **“callback function”** and **insert the file as seen in Image 1** shown in the textbox above. 
 
**Image 2**

![](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/imageLibPopup.png)


***

### `buildfire.imageLib.resizeImage(url, options);` (CDN mode)
Because users may upload large high resolution images to the image server, it may be necessary to resize the image before downloading it to the client to increase performance of your plugin. This method allows you to pass it the url of the image with options to resize it do download a smaller, properly sized image.

*arguments*
* `url` this is a url of any standard image given from the image lib or any other accessible source
* `options`
    * `width` int or 'full',optional, specifies the width to resize the image to. If 'full' will calculate 100% of device
    * `height` int or 'full',optional, specifies the height to resize the image to. If 'full' will calculate 100% of device
    * `disablePixelRation` bool,optional default `false`, disables the multiplier of the screens pixel ration to account for things like retina display

*result*

returns a new url referencing the new resized image source

*example*
```
var newUrl = buildfire.imageLib.resizeImage('https://www.google.com/images/srpr/logo11w.png', {width:400});
```

```
var newUrl = buildfire.imageLib.resizeImage('https://www.google.com/images/srpr/logo11w.png', {width:400,height:500});
```

```
var newUrl = buildfire.imageLib.resizeImage('https://www.google.com/images/srpr/logo11w.png', {height:500});
```


***

### `buildfire.imageLib.cropImage(url, options);` (CDN mode)
Because users may upload large high resolution images to the image server, it may be necessary to crop the image before downloading it to the client to increase performance of your plugin. This method allows you to pass it the url of the image with options to crop it do download a smaller, properly sized image.

*arguments*
* `url` this is a url of any standard image given from the image lib or any other accessible source
* `options`
    * `width` int, specifies the width to crop the image to
    * `height` int,specifies the height to crop the image to
    * `disablePixelRation` bool,optional default `false`, disables the multiplier of the screens pixel ration to account for things like retina display

*result*

returns a new url referencing the new cropped image source

*example*
```
var newUrl = buildfire.imageLib.cropImage('https://www.google.com/images/srpr/logo11w.png', {width:400,height:400});
```

***

=== 
## (DEPRECATED) 
### `buildfire.imageLib.local.resizeImage(url, options,callback);` (local mode)
This option will attempt to fetch the file from the local device if not found it will default back to CDN mode. Because this is meant for use on a physical device. When on the web it will revert to CDN mode. If the file is not located on the device it will also revert back to CDN mode automatically. 

*arguments*
* `url` this is a url of any standard image given from the image lib or any other accessible source
* `options`
    * `width` int or 'full',optional, specifies the width to resize the image to. If 'full' will calculate 100% of device
    * `height` int or 'full',optional, specifies the height to resize the image to. If 'full' will calculate 100% of device
    * `disablePixelRation` bool,optional default `false`, disables the multiplier of the screens pixel ration to account for things like retina display
    * `callback`: a function that is called with the resolved url that is called asynchronously. The standard parameter structure is (`error`,`url`)

*result*

When the `callback` function is called with a successful result it will return a local url or fall back to a CDN url. Either way may be used as any other image url would be

*example*
```
buildfire.imageLib.local.resizeImage('[imageurl]', {width:400}, function(err,imgUrl){
    document.getElementById('image1').src = imgUrl;
});
```

***
## (DEPRECATED) 
### `buildfire.imageLib.local.cropImage(url, options,callback);` (local mode)
This option will attempt to fetch the file from the local device if not found it will default back to CDN mode. Because this is meant for use on a physical device. When on the web it will revert to CDN mode. If the file is not located on the device it will also revert back to CDN mode automatically. 

*arguments*
* `url` this is a url of any standard image given from the image lib or any other accessible source
* `options`
    * `width` int or 'full',optional, specifies the width to resize the image to. If 'full' will calculate 100% of device
    * `height` int or 'full',optional, specifies the height to resize the image to. If 'full' will calculate 100% of device
    * `disablePixelRation` bool,optional default `false`, disables the multiplier of the screens pixel ration to account for things like retina display
    * `callback`: a function that is called with the resolved url that is called asynchronously. The standard parameter structure is (`error`,`url`)

*result*

When the `callback` function is called with a successful result it will return a local url or fall back to a CDN url. Either way may be used as any other image url would be

####DEPENDENCY
BuildFire uses [smartCrop.js](https://github.com/jwagner/smartcrop.js/) to intelligently crop the image locally. This is extremely useful. However requires you to import `smartcrop.js` from the SDK scripts folder
```
<script src='../../scripts/smartcop.js'></script>
```

*example*
```
buildfire.imageLib.local.cropImage('[imageurl]', {width:400}, function(err,imgUrl){
    document.getElementById('image1').src = imgUrl;
});
```

####EXAMPLE
There is an example of how to use local images in the SDK repository:
```
https://github.com/BuildFire/simpleBuildFireJSExamples/blob/master/exampleOfflineImage/widget/index.html
```
### Note:
Because the framework may adjust the width and height of the image based on pixel density it is always a good idea to constrain your image size with CSS and do not rely on the image size fitting perfectly