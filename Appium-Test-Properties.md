The key appium test properties are **webdriver.remote.url**, **webdriver.browser.type** & **webdriver.extra.capabilities**.

### Sample Test Properties for connecting to docker-android to **Samsung Galaxy S6** emulator to test the Calculator app
`webdriver.remote.url=http://127.0.0.1:4723/wd/hub`<BR>
`webdriver.browser.type=ANDROID`<BR>
`webdriver.extra.capabilities=platformVersion=8.1,deviceName=Samsung Galaxy S6,appPackage=com.android.calculator2,appActivity=com.android.calculator2.Calculator,automationName=UiAutomator2`<BR>