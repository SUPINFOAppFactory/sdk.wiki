1. Download the **SDK** from [here](https://github.com/BuildFire/sdk/archive/master.zip).
2. Create **an account** at [http://developer.buildfire.com](http://developer.buildfire.com)
3. Open **`scripts/appContext.js`** and **enter your appId** from the Developer Portal (top right of your screen) as a string in `window.appContext.currentApp`
4. If you choose to change your plugin folder name, **make sure you change** it as well in the `scripts/appContext.js` file.
5. Make sure when using the plugin tester, you **run your local environment as static web server and _not_ from your file system**. 
Most IDE's should work (WebStorm, Eclipse, Brackets, Visual Studio, ...etc)


**If you don't run it from a local server, your plugin won't run. https://github.com/SimbCo/httpster (If you don't have a current solution)**