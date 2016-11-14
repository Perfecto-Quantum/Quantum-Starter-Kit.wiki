Perfecto created two sets of predefined steps:
* [[Device related steps|perfecto-predefined-steps#device-predefined-steps]]
* [[Application related steps|perfecto-predefined-steps#application-predefined-steps]]

## Device predefined steps
| BDD step | Java step | Step operation |
| :--- | :--- | :--- |
| <sub>@Then("^I rotate the device to landscape$")</sub> | <sub>rotateToLandscape()</sub> | <sub>Rotates device to landscape</sub> |
| <sub>@Then("^I rotate the device to portrait$")</sub> | <sub>rotateToPortrait()</sub> | <sub>Rotates device to portrait</sub> |
| <sub>@Then("^I rotate the device$")</sub> | <sub>rotateDevice()</sub> | <sub>Rotates device</sub> |
| <sub>@Then("^I set the device location to the coordinates \"(.*?)\"$")</sub> | <sub>setLocationByCoordinates(String coordinates)</sub> | <sub>Sets device location to latitude-longitude coordinates string (decimal degrees)</sub> |
| <sub>@Then("^I set the device location to the address \"(.*?)\"$")</sub> | <sub>setLocationByAddress(String address)</sub> | <sub>Sets device location to address (Google Geocoding)</sub> |
| <sub>@Then("^the device coordinates must be \"(.*?)\"$")</sub> | <sub>assertLocationCoordinates(String coordinates)</sub> | <sub>Asserts device location is the latitude-longitude _coordinates_ string (decimal degrees); aborts if not</sub> |
| <sub>@Then("^the device coordinates should be \"(.*?)\"$")</sub> | <sub>boolean verifyLocationCoordinates(String coordinates)</sub> | <sub>Verifies device location is the latitude-longitude _coordinates_ string (decimal degrees); returns `true` if it is, `false` otherwise</sub> |
| <sub>@Then("^I reset the device location$")</sub> | <sub>resetLocation()</sub> | <sub>Resets device location</sub> |
| <sub>@Then("^I go to the device home screen$")</sub> | <sub>goToHomeScreen()</sub> | <sub>Brings device to home screen</sub> |
| <sub>@Then("^I swipe left$")</sub> | <sub>swipeLeft()</sub> | <sub>Swipes left</sub> | 
| <sub>@Then("^I swipe right")</sub> | <sub>swipeRight()</sub> | <sub>Swipes right</sub> | 
| <sub>@Then("^I scroll up$")</sub> | <sub>scrollUp()</sub> | <sub>Scrolls up</sub> |
| <sub>@Then("^I scroll down$")</sub> | <sub>scrollDown()</sub> | <sub>Scrolls down</sub> |
| <sub>@Then("^I lock the device for \"(\\d*\\.?\\d*)\" seconds$")</sub> | <sub>lockDevice(int seconds)</sub> | <sub>Locks device screen for the duration (seconds), and unlocks the device</sub> |
| <sub>@Then("^I set timezone to \"(.*?)\"")</sub> | <sub>setTimezone(String timezone)</sub> | <sub>Sets device timezone Id</sub> |
| <sub>@Then("^the device timezone must be \"(.*?)\"")</sub> | <sub>assertTimezone(String timezone)</sub> | <sub>Asserts device timezone is _timezone_; aborts if not</sub> |
| <sub>@Then("^the device timezone should be \"(.*?)\"")</sub> | <sub>boolean verifyTimezone(String timezone)</sub> | <sub>Verifies device timezone is _timezone_; returns `true` if it is, `false` otherwise</sub> |
| <sub>@Then("^I reset the device timezone$")</sub> | <sub>resetTimezone()</sub> | <sub>Resets device timezone Id</sub> |
| <sub>@Then("^I take a screenshot$")</sub> | <sub>takeScreenshot()</sub> | <sub>Gets device digital screenshot, and inserts it into execution report</sub> |
| <sub>@Then("^I take a screenshot and save to \"(.*?)\"$")</sub> | <sub>takeScreenshot(String repositoryPath)</sub> | <sub>Gets device digital screenshot, and saves it in the repository</sub> |
| <sub>@Then("^I hide keyboard$")</sub> | <sub>hideKeyboard()</sub> | <sub>Hides device keyboard</sub> |

## Application predefined steps
| BDD step | Java step | Step operation |
| :--- | :--- | :--- |
| <sub>@Then("^I start application by name \"(.*?)\"$")</sub> | <sub>startAppByName(String name)</sub> | <sub>Opens native app by its name</sub> |
| <sub>@Then("^I start application by id \"(.*?)\"$")</sub> | <sub>startAppById(String id)</sub> | <sub>Opens native app by its [[app Id|https://community.perfectomobile.com/series/21760/posts/995065]]</sub>|
|<sub> @Then("^I close application by name \"(.*?)\"$")</sub> | <sub>closeAppByName(String name)</sub> | <sub>Closes native app by its name</sub> |
| <sub>@Then("^I close application by id \"(.*?)\"$")</sub> | <sub>closeAppById(String id)</sub> | <sub>Closes native app by its app Id</sub> |
| <sub>@Then("^I clean application by name \"(.*?)\"$")</sub> | <sub>cleanAppByName(String name)</sub> | <sub>Cleans app data (including cache) by its name, and return app to its initial state</sub> |
| <sub>@Then("^I clean application by id \"(.*?)\"$")</sub> | <sub>cleanAppById(String id)</sub> | <sub>Cleans app data (including cache) by its [[app Id|https://community.perfectomobile.com/series/21760/posts/995065]], and returns app to its initial state</sub> |
| <sub>@Then("^I uninstall application by name \"(.*?)\"$")</sub> | <sub>uninstallAppByName(String name)</sub> | <sub>Uninstalls app by name from device</sub> |
| <sub>@Then("^I uninstall application by id \"(.*?)\"$")</sub> | <sub>uninstallAppById(String id)</sub> | <sub>Uninstalls app by [[app Id|https://community.perfectomobile.com/series/21760/posts/995065]] from device</sub> |
| <sub>@Then("^I install application \"(.*?)\"$")</sub> | <sub>installApp(String application)</sub> | <sub>Installs app (Android apk, iOS ipa, BlackBerry cod) from a path or Perfecto Lab repository on device</sub> |
| <sub>@Then("^I install instrumented application \"(.*?)\"$")</sub> | <sub>installInstrumentApp(String application)</sub> | <sub>Installs instrumented app (Android apk, iOS ipa, BlackBerry cod) from a path or Perfecto Lab repository on the device</sub> |
| <sub>@Then("^I uninstall all applications$")</sub> | <sub>resetApplications()</sub> | <sub>Uninstalls all non-preinstalled apps from device</sub> | 
| <sub>@Then("^application version should be \"(.*?)\"$")</sub> | <sub>boolean verifyAppVersion(String version)</sub> | <sub>Verifies app version is _version_; returns `true` if it is, `false` otherwise</sub> |
| <sub>@Then("^application version must be \"(.*?)\"$")</sub> | <sub>assertAppVersion(String version)</sub> | <sub>Asserts app version is _version_; aborts if not</sub> | 
| <sub>@Then("^application orientation should be \"(.*?)\"$")</sub> | <sub>boolean verifyAppOrientation(String orientation)</sub> | <sub>Verifies app orientation is _orientation_; returns `true` if it is, `false` otherwise</sub> |
| <sub>@Then("^application orientation must be \"(.*?)\"$")</sub> | <sub>assertAppOrientation(String orientation)</sub> | <sub>Asserts app orientation is _orientation_; aborts if not</sub> |
| <sub>@Then("^I click on \"(.*?)\"$")</sub> | <sub>iClick(String locator)</sub> | <sub>Clicks on element by [[Object Repository|https://github.com/PerfectoCode/Quantum/wiki/Object%20Repository]] locator</sub> |
| <sub>@Then("^I enter \"(.*?)\" to \"(.*?)\"$")</sub> | <sub>iSet(String text, String locator)</sub> | <sub>Sets the text of the app element  by [[Object Repository|https://github.com/PerfectoCode/Quantum/wiki/Object%20Repository]] locator</sub> |
| <sub>@Then("^\"(.*?)\" should exist$")</sub> | <sub>boolean verifyLocator(String locator)</sub> | <sub>Verifies app element exists; returns `true` if the element exists, `false` otherwise</sub> | 
| <sub>@Then("^\"(.*?)\" must exist$")</sub> | <sub>assertLocator(String locator)</sub> | <sub>Asserts app element exists; aborts if not</sub> | 
| <sub>@Then("^I should see text \"(.*?)\"$")</sub> | <sub>boolean verifyVisualText(String text)</sub> | <sub>Verifies text is visible on device, using _Visual Analysis_; returns `true` if it is, `false` otherwise</sub> |
| <sub>@Then("^I must see text \"(.*?)\"$")</sub> | <sub>asserVisualText(String text)</sub> | <sub>Asserts text is visible on device, using _Visual Analysis_; aborts if not</sub> |
| <sub>@Then("^I must see image \"(.*?)\"$")</sub> | <sub>assertVisualImg(String img)</sub> | <sub>Asserts image in [[Lab Repository|https://community.perfectomobile.com/posts/912493]] is visible on device, using _Visual Analysis_; aborts if not</sub> |
| <sub>@Then("^I should see image \"(.*?)\"$")</sub> | <sub>verifyVisualImg(String img)</sub> | <sub>Verifies image in [[Lab Repository|https://community.perfectomobile.com/posts/912493]] is visible on device, using _Visual Analysis_</sub> |
| <sub>@Then("^I switch to native context$")</sub> | <sub>switchNativeContext()</sub> | <sub>Switches to native [[context|https://community.perfectomobile.com/series/20208/posts/1072062]] (NATIVE_APP)</sub> |
| <sub>@Then("^I switch to webview context$")</sub> | <sub>switchWebviewContext()</sub> | <sub>Switches to web [[context|https://community.perfectomobile.com/series/20208/posts/1072062]] (WEBVIEW)</sub> |
| <sub>@Then("^I switch to visual context$")</sub> | <sub>switchVisualContext()</sub> | <sub>Switches to visual [[context|https://community.perfectomobile.com/series/20208/posts/1072062]] (VISUAL)</sub> |
| <sub>@Then("^I wait for \"(\\d*\\.?\\d*)\" seconds$")</sub> | <sub>waitFor(long seconds)</sub> | <sub>Sleeps specified duration (seconds) before continuing execution</sub> | 
| <sub>@Then("^I wait \"(\\d*\\.?\\d*)\" seconds for \"(.*?)\" to appear$")</sub> | <sub>waitToAppear(long seconds, String locator)</sub> | <sub>Fluently waits specified duration (seconds) for app element (by [[Object Repository|https://github.com/PerfectoCode/Quantum/wiki/Object%20Repository]] locator) to appear on device</sub> |
| <sub>@Then("^I wait \"(\\d*)\" seconds to see the text \"(.*?)\"$")</sub> | <sub>waitForText(int seconds, String text)</sub> | <sub>Fluently waits specified duration (seconds) for text to be visible on device, using _Visual Analysis_</sub> |
| <sub>@Then("^I wait \"(\\d*)\" seconds to see the image \"(.*?)\"$")</sub> | <sub>waitForImg(int seconds, String image)</sub> | <sub>Fluently waits specified duration (seconds) for image in [[Lab Repository|https://community.perfectomobile.com/posts/912493]] to be visible on device, using _Visual Analysis_</sub> |
| <sub>@Then("^I wait \"(\\d*\\.?\\d*)\" seconds for elements to appear$")</sub> | <sub>waitToAppear(long seconds)</sub> | <sub>Sets implicit wait duration (seconds)</sub> |
| <sub>@Then("^I open browser to webpage \"(.*?)\"$")</sub> | <sub>navigateToURL(String url)</sub> | <sub>Opens browser at specified URL</sub> |

