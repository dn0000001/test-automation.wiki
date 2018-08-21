The **AssertsUtil** class contains custom matchers not part of **org.hamcrest.Matchers** but are useful.  

**Custom Matchers:**<BR>
* Regular Expression matcher - **AssertsUtil.matchesRegex**
* Does NOT match Regular Expression matcher - **AssertsUtil.doesNotMatchRegex**
* Contains string ignoring case matcher - **AssertsUtil.containsStringIgnoringCase**
* Does not contain string ignoring case matcher - **AssertsUtil.doesNotContainStringIgnoringCase**
* Starts with ignoring case matcher - **AssertsUtil.startsWithIgnoringCase**
* Ends with ignoring case matcher - **AssertsUtil.endsWithIgnoringCase**
* Is Element Displayed matcher - **AssertsUtil.isElementDisplayed**
* Is Element Disabled matcher - **AssertsUtil.isElementDisabled**
* Is Element Enabled matcher - **AssertsUtil.isElementEnabled**
* Is Element Ready matcher - **AssertsUtil.isElementReady**
* Is Element Removed matcher - **AssertsUtil.isElementRemoved**
* Is Page Component Displayed matcher - **AssertsUtil.isComponentDisplayed**
* Is Page Component Disabled matcher - **AssertsUtil.isComponentDisabled**
* Is Page Component Enabled matcher - **AssertsUtil.isComponentEnabled**
* Is Page Component Ready matcher - **AssertsUtil.isComponentReady**
* Is Page Component Removed matcher - **AssertsUtil.isComponentRemoved**

**Usage Examples:**<BR>
* Using the regular expression matcher<BR>
`// Verify that the word 'something' is in the actual text`<BR>
`assertThat("Testing Something Interesting", AssertsUtil.matchesRegex(".*Something.*"));`<BR>

* Using the does not match regular expression matcher<BR>
`// Verify that the word 'boring' is NOT in the actual text`<BR>
`assertThat("Testing Something Interesting", AssertsUtil.doesNotMatchRegex(".*boring.*"));`<BR>

* Using contains string ignoring case matcher<BR>
`// Verify that the word 'test' ignoring case is in the actual text`<BR>
`assertThat("Testing Something Interesting", AssertsUtil.containsStringIgnoringCase("test"));`<BR>

* Using does not contain string ignoring case matcher<BR>
`// Verify that the word 'boring' ignoring case is NOT in the actual text`<BR>
`assertThat("Testing Something Interesting", AssertsUtil.doesNotContainStringIgnoringCase("boring"));`<BR>

* Using starts with ignoring case matcher<BR>
`// Verify that the word 'test' ignoring case is at the start of the actual text`<BR>
`assertThat("Testing Something Interesting", AssertsUtil.startsWithIgnoringCase("test"));`<BR>

* Using ends with ignoring case matcher<BR>
`// Verify that the word 'interesting' ignoring case is at the end of the actual text`<BR>
`assertThat("Testing Something Interesting", AssertsUtil.endsWithIgnoringCase("interesting"));`<BR>

******

* Using element displayed matcher<BR>
`// Verify that the element is displayed`<BR>
`assertThat("Element is displayed", element, AssertsUtil.isElementDisplayed());`<BR>

* Using element disabled matcher<BR>
`// Verify that the element is disabled`<BR>
`assertThat("Element is disabled", element, AssertsUtil.isElementDisabled());`<BR>

* Using element enabled matcher<BR>
`// Verify that the element is enabled`<BR>
`assertThat("Element is enabled", element, AssertsUtil.isElementEnabled());`<BR>

* Using element ready matcher<BR>
`// Verify that the element is ready`<BR>
`assertThat("Element is ready", element, AssertsUtil.isElementReady());`<BR>

* Using element removed matcher<BR>
`// Verify that the element is removed`<BR>
`assertThat("Element is removed", element, AssertsUtil.isElementRemoved());`<BR>

******

* Using page component displayed matcher<BR>
`// Verify that the page component is displayed`<BR>
`assertThat("Page component is displayed", component, AssertsUtil.isComponentDisplayed());`<BR>

* Using page component disabled matcher<BR>
`// Verify that the page component is disabled`<BR>
`assertThat("Page component is disabled", component, AssertsUtil.isComponentDisabled());`<BR>

* Using page component enabled matcher<BR>
`// Verify that the page component is enabled`<BR>
`assertThat("Page component is enabled", component, AssertsUtil.isComponentEnabled());`<BR>

* Using page component ready matcher<BR>
`// Verify that the page component is ready`<BR>
`assertThat("Page component is ready", component, AssertsUtil.isComponentReady());`<BR>

* Using page component removed matcher<BR>
`// Verify that the page component is removed`<BR>
`assertThat("Page component is removed", component, AssertsUtil.isComponentRemoved());`<BR>
