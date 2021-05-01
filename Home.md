Welcome to the test-automation wiki!

[A good framework overview and explanation](https://github.com/braimanm/selenium-uitaf) as this framework is more or less based on the same principals and uses some of the same libraries.

### IntelliJ Run Configuration
This IntelliJ Run Configuration reads the configuration test.properties to determine the suite of tests to run (and the other configurations.)  See [TestProperties.java](https://github.com/dn0000001/test-automation/blob/master/taf/src/main/java/com/taf/automation/ui/support/TestProperties.java) for available configuration options.

![IntelliJ Run Configuration](https://user-images.githubusercontent.com/41522981/79047996-fe294200-7be7-11ea-878f-5968f106d928.jpg)

The most important setting is adding the maven goal of clean package.

The easiest way to generate the configuration is to put a break point in RunTests.java on the first line of the main method, then run in debug mode and stop when the break point is triggered.  You can then edit the configuration that IntelliJ created.

If you are an advanced user and want to build & run faster, then see [here](https://github.com/dn0000001/test-automation/wiki/How-to-speed-up-the-build-to-run-tests-locally-and-see-the-report)

### Appium (Android) Setup Instructions
1. [Setting up docker with android emulator & appium](https://github.com/dn0000001/test-automation/wiki/Setting-up-docker-with-android-emulator-&-appium)
1. [Connecting Appium Desktop to an android emulator to inspect the app](https://github.com/dn0000001/test-automation/wiki/Connecting-Appium-Desktop-to-an-android-emulator-to-inspect-the-app)
1. [Appium Test Properties](https://github.com/dn0000001/test-automation/wiki/Appium-Test-Properties)