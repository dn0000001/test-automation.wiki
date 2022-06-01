The key appium test properties are **webdriver.remote.url**, **webdriver.browser.type** & **webdriver.extra.capabilities**.

### Sample Test Properties for connecting to docker-android to **Samsung Galaxy S6** emulator to test the Calculator app
`webdriver.remote.url=http://127.0.0.1:4723/wd/hub`<BR>
`webdriver.browser.type=ANDROID`<BR>
`webdriver.extra.capabilities=appium:platformVersion=8.1,appium:deviceName=Samsung Galaxy S6,appium:appPackage=com.android.calculator2,appium:appActivity=com.android.calculator2.Calculator,appium:automationName=uiautomator2`<BR>