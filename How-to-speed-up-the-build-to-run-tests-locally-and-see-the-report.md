The project test-automation consists of 2 modules.  The taf module that contains only framework specific code and the automation-tests module that contains the test specific code.  The taf module should rarely have changes as it has the framework code.  However, the automation-tests module will change constantly as tests are added or modified.  So, only building the modified module can save time once the project gets large when you need to see the report locally.  Since, the project is using maven the following Maven configurations can be created to do this.

## Maven configurations that are needed
### App Install
Needs to have been run previously to ensure dependencies are available in your local maven repo.  It is recommended to run when there are any changes to TAF.  However, it is possible to only build the TAF in this case as well.
<BR>
***

**Working Directory:**  /workspace/test-automation<BR>
**Command Line:**  clean install
<BR>
***

![001-app-install](https://user-images.githubusercontent.com/16737173/116792401-57337480-aa8e-11eb-815e-eed46009df0a.jpg)
<BR>**Note**:  The screenshot has package which was found to be redundant and it was removed.

### TAF Only
Any changes to TAF and run this (or App Install)
<BR>
***

**Working Directory:**  /workspace/test-automation/taf<BR>
**Command Line:**  clean install
<BR>
***

![002-taf-only](https://user-images.githubusercontent.com/16737173/116792415-74684300-aa8e-11eb-9682-b98f29189d69.jpg)
<BR>**Note**:  The screenshot has package which does work but to be safe it was changed to install.

### Weave Tests Only
Needs to be run every time there are code changes to automation-tests to weave the steps for the report and create the JAR to be run.  This is assuming IntelliJ has already compiled the code which it does by default automatically on any change.
<BR>
***
**Working Directory:**  /workspace/test-automation/automation-tests<BR>
**Command Line:**  resources:resources aspectj:compile jar:jar
<BR>
***

![003-weave-tests-only-with-resources](https://user-images.githubusercontent.com/16737173/116792455-a5487800-aa8e-11eb-8ce5-a65a2e155986.jpg)

## Application configurations that are needed
### RunTests - No Maven
This is application configuration runs all the tests (without building anything.)
<BR>
***

-cp automation-tests<BR>
**Target Class:**  com.automation.common.ui.run.RunTests<BR>
**Working Directory:**  /workspace/test-automation
<BR>
***

![004-run-tests-no-maven](https://user-images.githubusercontent.com/16737173/116792465-bb563880-aa8e-11eb-9a01-e002b16612ef.jpg)

## Usage of the configurations
### Only automation-tests module code changes
Run the configurations in order:
1. Weave Tests Only
1. RunTests - No Maven

### TAF module code changes - Fast Way
Run the configurations in order:
1. TAF Only
1. Weave Tests Only
1. RunTests - No Maven

### TAF module code changes - Slow Way (but ensures no issues)
Run the configurations in order:
1. App Install
1. RunTests - No Maven

