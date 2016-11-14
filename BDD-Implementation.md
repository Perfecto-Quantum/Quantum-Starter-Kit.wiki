Now, let's start working through the process of test definition using Cucumber, to create a set of scenarios, and for each define the steps to be taken.

# Creating your test
After cloning your project from github, the test body section resides under the _src/_ folder.

To write your test:

1.	Open your test as a Maven project in [Eclipse](BDD-Implementation#in-eclipse)/[IntelliJ](BDD-Implementation#in-intellij)

2.	[Write your test](BDD-Implementation#writing-the-test) by creating scenarios using [[BDD steps|BDD-Implementation#using-perfecto-pre-defined-steps-to-write-test-scenarios]] and [[utilizing application objects|BDD-Implementation#using-objects-from-the-object-repository]] from the [[Object Repository|Object Repository]], and [[setting their values|BDD-Implementation#setting-field-values-in-your-test]] when necessary.

3.	Add [[tags|BDD-Implementation#using-tags-in-your-tests]] to your scenarios to group them in test execution in the [[TestNG.xml|Quantum TestNG File]] file.

## Opening test for editing

### In Eclipse

1.	Select **File > Import**.

2.	Select **Maven > Existing Maven project**.

3.	Click **Next**, and then **Browse** to the cloned project's local location.

4.	Open the application's _.feature_ file in the _features/_ folder under _test/_.

### In IntelliJ

:information_source: Reminder! If you are an IntelliJ Community user, verify you have Cucumber installed, to ensure that Cucumber commands are available and recognized, and auto-complete works as it should.

1.	Select **File > Open**.

2.	Browse to the _test/_ folder and open the _pom.xml_ file under it.

3.	Select **File > Settings**, and verify your git location is added to the _Maven home directory_ list.

4.	Open the application's _.feature_ file in the _features/_ folder under _test/_.

## Writing the test

### Test general structure

All test files have a _.feature_ extension.

Each feature file is comprised of:

* An opening Feature statement in the format

```
Feature: general test description
```

* A sequence of Scenario blocks, each in the format
 
```
Scenario: scenario description
A sequence of Given/When/Then/And statements defining the test scenario
```

* You may precede the _Feature_, as well as any of its _Scenarios_, by a [[tag|BDD-Implementation#using-tags-in-your-tests]] to mark the test in general, or some of its scenarios, to execute as a complex.

**Example for a feature file:**
```
@tag
Feature: community example test

  @tag
  Scenario: login to community
    Given I open browser to webpage "https://community.perfectomobile.com/"
    When I go to login page
    Then "login.user" must exist
    When I fill user "<USERNAME>" and password "<PASSWORD>"
    And I click on "button.submit"
    Then I wait for "5" seconds
    And I click on "button.menu"
    And I should see text "Hi, <USERNAME>!"
    And I take a screenshot

  @tag
  Scenario: search community
    Given I open browser to webpage "https://community.perfectomobile.com/"
    When I click on "button.search"
    And I enter "Appium" to "community.search"
    Then I must see text "Popular"
```

### Using Perfecto pre-defined steps to write test scenarios

Cucumber tests, or features, are made of scenarios.

Each test scenario is made of a sequence of [Given/When/Then](https://github.com/cucumber/cucumber/wiki/Given-When-Then) steps, as well as expand them by using [And/But](https://github.com/cucumber/cucumber/wiki/Given-When-Then#and-but) combinations.

For each test scenario you begin to write, auto-complete lists are opened (in Eclipse requires a CTRL-SPACE) at various points in the process to ease your way through scenario creation, as demonstrated in the figure below.

![The Given step auto-complete in various phases](https://github.com/PerfectoCode/Samples/wiki/img/stepPhases-autoComplete.png)

The auto-complete lists are taken from:

* **Perfecto added steps** - in the _steps/_ folder under _main/_. Read [[here|Perfecto predefined steps]] for a list of available Perfecto pre-defined steps.

* **Your customized steps** - in the _steps/_ folder under _test/_. Read [[here|Creating customized steps]] on creating your own customized steps.

### Using objects from the Object Repository
When you write a step that includes an action, e.g. button-click, you should find that button object definition in the [[Object Repository|Object Repository]], and copy its object-logical-id.
You might need to use some tool (such as _Object Spy_ or _Firepath_, or alternatively consult one of the Object Repository creators) to verify which of the object definitions in the Object Repository matches the object you're looking for,

**Example:**
If your test includes a scenario with the step
```
When I click on ".*"
```
and the button you want to click is named **Search**, look in the [[Object Repository|Object Repository]] for that button definition.

Let's suppose we found its definition in the Object Repository to be
``` 
button.search = xpath="//button[@text='Search']"
```
Replace the `".*"` in the step with `button.search`, so the final step will be
```
When I click on button.search
```

### Setting field values in your test
There are two ways to set values to your fields:
* Insert the data as hard-coded into your test code
* Use QAF Data-Driven mode, in which values are set into an external data file (such as an Excel sheet), with the first row defining the column names.

Look in these [[BDD samples|https://github.com/PerfectoCode/Quantum/tree/master/BDDSample/src/test/java/com/perfectomobile/quantum/features]] to understand how two use these two modes. Be sure to first read their README file.

### Using tags in your tests
You can use tags to mark certain tests or test scenarios combinations to execute as a complex, e.g. for regression tests.

Defining the scenario filtering is done via the TestNG.xml file. Read [[here|Quantum TestNG File]] for instructions on how to specify which tags from your test should be executed.
