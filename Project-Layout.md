##Project Structure

###Description 
Below is the structure of the basic Quantum project found in Git. The main folders and files of interest are:
****
 **> resources folder** - folder that contains the [application.properties](The application.properties file) file and the [Object Repository](Object Repository) files.
****
 **> src folder** - this folder has two main sub-folders, _main_ and _test_. You should concentrate efforts in the _test_ folder.
****
**> features folder** in _test/java/com.perfectomobile/quantum_ is where your [BDD tests](https://github.com/PerfectoCode/Quantum/wiki/BDD-Implementation) are stored.
****
**> java.tests folder** in _test/java/com.perfectomobile/quantum_ is where your [Java tests](https://github.com/PerfectoCode/Quantum/wiki/java Implementation) are stored.
****
**> config folder** in _test/resources_ is where the [testNG files](https://github.com/PerfectoCode/Quantum/wiki/Quantum%20TestNG%20File) are located.
****
**> data folder** in _test/resources_ is where your data files reside, for data-driven tests. Data files may be in one of the following formats: Excel _csv_ or _xls_, _json_, or _xml_.
****
###Structure as shown in IntelliJ
![BDDSample struct](https://github.com/PerfectoCode/Quantum/wiki/img/quantumFiles2.png)