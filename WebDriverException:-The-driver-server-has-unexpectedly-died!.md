There are multiple reasons this exception could occur.  The main reason with this project is the driver(s) being used are the placeholders (text files) instead of the real WebDrivers.

**Solution**:  Ensure that you replace the placeholder driver(s) you want to use with the real WebDriver(s) in the correct folder:  **/taf/src/main/resources/webdrivers/**

### Where to get the drivers
* For IE (IEDriverServer):  http://selenium-release.storage.googleapis.com/index.html
* For Edge (Microsoft WebDriver/EdgeDriver):  https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/
* For Chrome (ChromeDriver):  http://chromedriver.chromium.org/
* For Firefox (GeckoDriver):  https://github.com/mozilla/geckodriver/releases