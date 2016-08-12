This section of `buildfire.js` helps you request and watch the location of the device. 

#Prerequisite
In you `plugin.json` file make sure you add in the `GEO` feature
`"features" : ['GEO']`
If you skip this it will work however it will be using html5 to resolve.
note: While HTML5 allows you to request the users location it will ask for additional permissions and lack additional features provided in the BuildFire framework.

Running Example:
```
https://github.com/SUPINFOAppFactory/simpleAppFactoryJSExamples/blob/master/exampleGPSTracker/widget/index.html
```

##`getCurrentPosition `
### `buildfire.geo.getCurrentPosition(options,callback)`
this function allows you get the devices current location
#### Arguments
- `options` 
    * enableHighAccuracy: Provides a hint that the application needs the best possible results. By default, the device attempts to retrieve a Position using network-based methods. Setting this property to true tells the framework to use more accurate methods, such as satellite positioning. (Boolean)

    * timeout: The maximum length of time (milliseconds) that is allowed to pass from the call to navigator.geolocation.getCurrentPosition or geolocation.watchPosition until the corresponding geolocationSuccess callback executes. If the geolocationSuccess callback is not invoked within this time, the geolocationError callback is passed a PositionError.TIMEOUT error code. (Note that when used in conjunction with geolocation.watchPosition, the geolocationError callback could be called on an interval every timeout milliseconds!) (Number)

    * maximumAge: Accept a cached position whose age is no greater than the specified time in milliseconds. (Number)
        
- `callback (error, position)` is a function that is called when the geo location has beed retrieved 
    * `error` an object with error information, null if no error
    * `position` uses HTML5 compliant structure
        * `coords` object that contains the coordinates 
            * `latitude`	The latitude as a decimal number
            * `longitude`	The longitude as a decimal number
            * `accuracy`	The accuracy of position
            * `altitude`	The altitude in meters above the mean sea level
            * `altitudeAccuracy`	The altitude accuracy of position
            * `heading`	The heading as degrees clockwise from North
            * `speed`	The speed in meters per second
        * `timestamp`	The date/time of the response



#### Example
```
 buildfire.geo.getCurrentPosition(
                null,
                function (err,position) {
                    if (err)
                        alert(err);
                    else
                        alert('Latitude: '          + position.coords.latitude          + '\n' +
                                  'Longitude: '         + position.coords.longitude         + '\n' +
                                  'Altitude: '          + position.coords.altitude          + '\n' +
                                  'Accuracy: '          + position.coords.accuracy          + '\n' +
                                  'Altitude Accuracy: ' + position.coords.altitudeAccuracy  + '\n' +
                                  'Heading: '           + position.coords.heading           + '\n' +
                                  'Speed: '             + position.coords.speed             + '\n' +
                                  'Timestamp: '         + position.timestamp                + '\n');                }
        );
```

##`watchPosition `
### `buildfire.geo.watchPosition(options,callback)`
this function allows you watch the devices location and will update you when a change occurs

#### Arguments
- `options` 
    * enableHighAccuracy: Provides a hint that the application needs the best possible results. By default, the device attempts to retrieve a Position using network-based methods. Setting this property to true tells the framework to use more accurate methods, such as satellite positioning. (Boolean)

    * timeout: The maximum length of time (milliseconds) that is allowed to pass from the call to navigator.geolocation.getCurrentPosition or geolocation.watchPosition until the corresponding geolocationSuccess callback executes. If the geolocationSuccess callback is not invoked within this time, the geolocationError callback is passed a PositionError.TIMEOUT error code. (Note that when used in conjunction with geolocation.watchPosition, the geolocationError callback could be called on an interval every timeout milliseconds!) (Number)

    * maximumAge: Accept a cached position whose age is no greater than the specified time in milliseconds. (Number)
        
- `callback (position)` is a function that is called when the geo location has beed retrieved. 
    * `position` uses HTML5 compliant structure
        * **'watchId'**        the id you need to keep hold of to clear the watcher when you no longer need it           
        * `coords` object that contains the coordinates 
            * `latitude`	The latitude as a decimal number
            * `longitude`	The longitude as a decimal number
            * `accuracy`	The accuracy of position
            * `altitude`	The altitude in meters above the mean sea level
            * `altitudeAccuracy`	The altitude accuracy of position
            * `heading`	The heading as degrees clockwise from North
            * `speed`	The speed in meters per second
        * `timestamp`	The date/time of the response


#### Example
```
 buildfire.geo.watchPosition(
                {timeout:30000},
                function (position) {
                        var element = document.getElementById('geolocation');
                        element.innerHTML = 'Latitude: '  + position.coords.latitude      + '<br />' +
                        'Longitude: ' + position.coords.longitude     + '<br />' +
                        '<hr />'      + element.innerHTML;

} );
```


##`clearWatch`
### `buildfire.geo.clearWatch(watchId,callback)`
this function allows you stop watching the location changes of the device

#### Arguments
- `watchId` is the id you were given in the callback of the watcher.
- `callback ()` is an optional function that is called when the watcher is cleared

#### Example
```
 buildfire.geo.clearWatch(watchId);
```