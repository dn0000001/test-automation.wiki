Sometimes you may only know part of a locator at compile time and it is only at runtime that you know the exact locator.  For example, you have 2 locators, 1 generic locator that gives you the list of all the elements and a 2nd locator that you can get the specific element based on position and each element is a separate page object.  There is AJAX on the page such that the elements will become stale after certain actions and you can only locate the elements for each page object (of the list) relative to a core element.  Using the AjaxVisibleElementLocator to find the elements in this case is not useful because all @FindBy locators need to be static.

The solution to this problem is to use the DynamicElementLocator to find the elements.  This allows you to have aliases in your locators which you can initialize at runtime such that you do not need to ensure that the 'core' element is not stale.

**Examples:**<BR>
1. See [HerokuappRow](https://github.com/dn0000001/test-automation/blob/master/automation-tests/src/main/java/com/automation/common/ui/app/pageObjects/HerokuappRow.java) which models a row in a table
1. See [HerokuappRowTable1](https://github.com/dn0000001/test-automation/blob/master/automation-tests/src/main/java/com/automation/common/ui/app/pageObjects/HerokuappRowTable1.java) which models a row in a table
1. Another example:<BR>
`/**`<BR>
 `* Container page that uses dynamic locators`<BR>
 `*/`<BR>
`public class ContainerPage extends PageObject {`<BR>
&nbsp;&nbsp;`Map<String, String> substitutions;`<BR><BR>
&nbsp;&nbsp;`@FindBy(css = ".overview.table [data-item-row]:nth-of-type(${POSITION})")`<BR>
&nbsp;&nbsp;`WebComponent coreContainer;`<BR><BR>
&nbsp;&nbsp;`/**`<BR>
&nbsp;&nbsp;`* Initialize page for dynamic locators`<BR>
&nbsp;&nbsp;`*`<BR>
&nbsp;&nbsp;`* @param context`<BR>
&nbsp;&nbsp;`*/`<BR>
&nbsp;&nbsp;`public void initPage(TestContext context) {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`Utils.initPage(context, this, getSubstitutions());`<BR>
&nbsp;&nbsp;`}`<BR><BR>
&nbsp;&nbsp;`private Map<String, String> getSubstitutions() {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`if (substitutions == null) {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`substitutions = new HashMap<String, String>();`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`}`<BR><BR>
&nbsp;&nbsp;&nbsp;&nbsp;`return substitutions;`<BR>
&nbsp;&nbsp;`}`<BR><BR>
&nbsp;&nbsp;`public void addSubstitution(String key, String value) {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`substitutions = getSubstitutions();`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`substitutions.put(key, value);`<BR>
&nbsp;&nbsp;`}`<BR><BR>
&nbsp;&nbsp;`...`<BR>
&nbsp;&nbsp;`...`<BR>
&nbsp;&nbsp;`...`<BR>
&nbsp;&nbsp;`}`<BR><BR>
`public class TestPage extends PageObject {`<BR>
&nbsp;&nbsp;`@XStreamOmitField`<BR>
&nbsp;&nbsp;`@FindBy(css = ".overview.table [data-item-row]")`<BR>
&nbsp;&nbsp;`private List<WebElement> rowContainers;`<BR><BR>
&nbsp;&nbsp;`...`<BR>
&nbsp;&nbsp;`...`<BR>
&nbsp;&nbsp;`...`<BR>
&nbsp;&nbsp;`public List<ContainerPage> getContainers() {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`List<ContainerPage> rows = new ArrayList<ContainerPage>();`<BR><BR>
&nbsp;&nbsp;&nbsp;&nbsp;`int position = 1;`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`for (WebElement element : rowContainers) {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ContainerPage item = new ContainerPage();`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`item.addSubstitution("POSITION", String.valueOf(position));`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// It is important to cast context for the correct method to be used`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`item.initPage((TestContext) getContext());`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rows.add(item);`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`position++;`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`}`<BR><BR>
&nbsp;&nbsp;&nbsp;&nbsp;`return rows;`<BR>
&nbsp;&nbsp;`}`<BR><BR>
`}`<BR>
