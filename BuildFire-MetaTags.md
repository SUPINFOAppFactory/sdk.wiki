#`BuildFire MetaTags`

There are different functionalities which affect your widget index page and it may be useful in your case by adding an HTML Meta Tags with name buildfire like the following : 


``` <meta name="buildfire" content="disableTheme"> ```

Here is a list of the available Meta Tags and the functionality for each :

* disableTheme : by adding this meta tag your html page will not be affected by the whole app theme which has been selected by the app owner .

``` <meta name="buildfire" content="disableTheme"> ```

* disableFastClick : by adding this meta tag the functionality for the fastclick.js library will not be applied to your html page . for more information about fastClick.js please check https://github.com/ftlabs/fastclick

``` <meta name="buildfire" content="disableFastClick"> ```

* disableExternalLinkOverride : by adding this meta tags all the anchor elements in your page will not be opened through InAppBrowser plugin instead it will allow the anchor element to be open in the standard cordova webview . for more information about InAppBrowser plugin please check https://github.com/apache/cordova-plugin-inappbrowser.


#### Note

If you need to use a combination of BuildFire meta tags you have to do it like the following and not adding multiple BuildFire meta tags to your page : 

``` <meta name="buildfire" content="disableTheme,disableFastClick"> ```


  