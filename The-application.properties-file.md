##**application.properties** File
The _application.properties_ file is located in the **_resources_** folder and contains the settings for the driver created for the test suite. These should be set once for all tests run by the package and specify the high-level parameters of the tests.
 
The basic values set in this configuration file include:
- __appium.capabilities.automationName__ - object tree type for object identification. For native or hybrid applications value will be _Appium_. For web applications value will be _Perfecto_.

Values that identify the application to test include:
- __env.baseurl__ - the URL of the WEB application, provided when testing a Web application.
- __driver.capabilities.browserName__ - mobile browser to use for web application, values can be either **MobileOS** (default browser of mobile device), **Chrome**, or **Safari**
- __driver.capabilities.bundleId__ - the package name of application, provided when testing an iOS application.
- __driver.capabilities.appPackage__ - the package name of application, provided when testing an Android application.
- __driver.capabilities.appActivity__ - application _activity_ to start, provided for Android application, if not starting from default activity.
- __driver.capabilities.appName__ - display name of the application, provided for mobile application.

Values used for Perfecto settings include:
- __driver.capabilities.scriptName__ - String used as header of the execution report.
- __driver.name__ - indicates the type of automation driver to create. For purposes of Quantum, use the value **_appiumRemoteDriver_**.

Values used internally by the underlying automation driver include:
- __selenium.wait.timeout__ - number of milliseconds to wait for display action to complete.
- __selenium.success_screenshots__ - indicates if screenshots should be saved from successful checkpoints. Values are **1** (true) or **0** (false).




