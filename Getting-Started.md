This procedure leads you through the Quantum framework in phases:
* [Running one of the samples](Getting-Started#phase-i---running-sample-as-is) in the Quantum project as is.
* [Parallel execution](Getting-Started#phase-ii---parallel-execution) of all Quantum samples.
* [Diversifying test execution](Getting-Started#phase-iii---diversifying-test-execution) by manipulating test suites.
* [Viewing test execution results](Getting-Started#phase-iv---viewing-test-execution-results-in-perfecto-reporting)
* [Advanced Quantum features](Getting-Started#advanced-quantum-features)

## Phase I - Running sample as is
In this phase, you'll run a single Quantum sample. As you continue to the next phases, you'll learn how to add more tests/scenarios to your test execution.
The samples are located under the src/test/java/com.perfectomobile.quantum/features/ folder.

1.      Download the [Quantum git project](https://github.com/PerfectoCode/Quantum).<br>
Note the instructions in the project README file.
2.      Run your test.

The sample opens device browser at Google, searches for Perfecto Mobile, enters the site, and searches for Perfecto Object Spy.

## Phase II - Parallel execution
To run all samples in parallel, you need to configure the _TestNG.xml_ file, which is located under the _src/test/resources/config/_ folder.

1.      For each of the test suites (enclosed within <test>...</test>), set the _enabled_ property value to _true_.
2.      In the _CommunityExample_ file, replace the USERNAME and PASSWORD with a Perfecto Community account's credentials.
3.      In the _testData.json_ (under the _resources/data_ folder) file, insert credentials for two Perfecto Community accounts.
4.      Run your test in the same manner as before.

This results in running 2 additional samples, both logging into Perfecto Community and searching for "Appium"; one uses hard coded credentials, and the other retrieves them from an external input file.

## Phase III - Diversifying test execution
You can set each of the test suites to run on a different type of device, and to include different scenarios. For that, you need to manipulate the contents of the various test suites in the _TestNG.xml_ file.
Modify **only** the test suites not related to the Google sample we started with.

1. Replace the current tag in the community samples, so that in the _CommunityExample.feature_ sample all tags are **@sampletag**, and in the _CommunityDataDrivenExample.feature_ sample - **@sampletagdd**. <br>You may of course use other values, or leave the tags as is, but use these tag values for demonstration's sake.
2. In the _TestNG.xml_ file, set the tag parameter value in one suite to **@sampletag**, and in the other - to **@sampletagdd**.<br>
That means, that the first test suite runs the CommunityExample sample, and the second - the CommunityDataDrivenExample sample.
3. To vary the devices used for each of the test suites, replace the capability parameter ("driver.capabilities.someCapability") in both suites with<br>
`<parameter name="driver.capabilities.platformName" value="Android"/>`.<br>
Set the value to "iOS" in the second test suite.<br>By that, you specify that the CommunityExample sample will run on an Android device (randomly allocated), and the CommunityDataDrivenExample sample - on an iOS device.<br>
**Note:** Generally, you can use any of the numerous device selection capabilities.
4.  Run your test in the same manner as before.<br>
You can follow your test execution on Perfecto Dashboard and see the three samples running on the specified device types.

## Phase IV - Viewing test execution results in Perfecto Reporting

All the previous executions were recorded, and may be viewed in Perfecto execution center, Reporting.

Let's proceed to naming your tests, so you can easily detect them in Perfecto Reporting and drill down to examine them in more detail.

1. In each of the feature files (the samples), set the Feature line at the top to<br>
`Feature: community login sample`
2. Run your test in the same manner as before.
3. To view the test execution report within Perfecto Reporting:
   * Enter your CQ Lab at https://<your CQ Lab>.perfectomobile.com.
   * Select the Reporting tab, and click the link to Perfecto Reporting (on the right).
   * Login using your CQ Lab credentials.<br><br>
All the last execution tests are listed in the Reporting execution center. The feature name you set in the sample before, appears as the test name on the left. 
4. To drill down into any of the specific test executions, click the test to view its Single Test Report for more execution details.


## Advanced Quantum features

Quantum has additional features to allow better customization to your specific application:
* Create your own [Object Repository](Object Repository) file to match your application objects. 
* Create a [[customized steps|Creating customized steps]] file to ease performing actions common in your application operation.
* Write tests using either [BDD](BDD-Implementation) or [Java](Java-Implementation).
* Configure the [TestNG.xml](Quantum TestNG File) to filter the tests to execute and the devices used in the test.

Configuration of the [application properties](The application.properties file) and the [TestNG.xml file](Quantum TestNG File), as well as creating object definitions in the [Object Repository](Object Repository) and [[creating customized steps|Creating customized steps]], require knowledge of Java, TestNG, and XPath.

:information_source: The [Perfecto plugin](https://www.perfectomobile.com/ni/resources/downloads/add-ins-plugins-and-extensions) enables access to real devices and desktop Web sessions in the CQ Lab, as well as easy-to-use [Object Spy](https://community.perfectomobile.com/series/18628) for mapping the application objects in the [Object Repository](Object Repository).
