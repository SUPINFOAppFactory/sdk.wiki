#`buildfire.deeplink`

This is an object within the `buildfire` singleton that is responsible for receiving deep link data and compiling deep links for use.

## What is a deep link?
a deep link is similar to a URL you use on the web. However, it has two major distinctions. 
* the protocol is different the your standard http:// or https://
* and it doesn't trigger a your browser to open up a page

It relies on applications installed on your device that assumes the responsibility of handing that custom protocol / schema. In this case it would be your app. With a deep link and the app installed you can not only open the app with the link... you can drill down to a particular plugin. That functionality is taken care of by the BuildFire framework.

There are some times where you would want to drill down even further into a plugin. This is where the custom development comes in


## Methods

### `buildfire.deeplink.setData(obj, options, callback)` 
this takes in an object and compiles a deep link with your needed data so that the user may use the link to send others directly into the widget and pass your needed data to your widget so you can use `buildfire.deeplink.getData(callback)` to retrieve your data and do whatever you need with it.This is ONLY used in the Controller. 

`Note : options is not used for the time being you can send it as null`
#### example
```
buildfire.deeplink.setData({myWidgetData : 'data'} , null , function(err,result) {
alert(result);//The result will be like the following : appdc3app://plugin/ba4139dd-09c6-4121-aa4a-c72570af07fc-9997799406344?dld=%7B%22myWidgetData%22%3A%22data%22%7D
});

```


### `buildfire.deeplink.getData(callback)` 
this takes in a callback function that you can call to retrieve your deeplink data if the app get triggered from deeplink Url . This is ONLY used in the widget. Use the `data` to help you navigate deeply into your widget. `data` will be of type `object`

#### example
```
buildfire.deeplink.getData(function(data){
    if(data) alert('deep link data: ' + data);// in case we used the above example to set the deep link data , the object will be : {myWidgetData : 'data'}
});

```

### `buildfire.deeplink.template.get(callback)` 
this will return the deep link URL for your plugin with the attached Deep Link Data from your side which you've already attach with `buildfire.deeplink.setData(obj,callback)`  

#### example
```
buildfire.deeplink.template.get(function(err,result) {
alert(JSON.stringify(result)); 
// in case we used the above example to set the data 
// the result will be : appdc3app://plugin/ba4139dd-09c6-4121-aa4a-c72570af07fc-9997799406344?dld=%7B%22myWidgetData%22%3A%22data%22%7D 
// if there is no deep link data it will be : appdc3app://plugin/ba4139dd-09c6-4121-aa4a-c72570af07fc-9997799406344
});

```

### `buildfire.deeplink.createLink(obj)` **obsolete**
this takes in an object or string and compiles a deep link so that the user may use the link to send others directly into the widget sub section

**(obsolete) use buildfire.template.get instead** 

#### example
```
alert ( buildfire.deeplink.createLink('section:7') );

```