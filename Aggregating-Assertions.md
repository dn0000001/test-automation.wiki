There are times when you want a group of asserts to run before any failure occurs.  (Normally, to gather more information to debug the failure.)  Assertions do not allow this behaviour as execution stopped upon the 1st assertion failure.

However, to bypass this normal assertion behaviour, there is the **AssertAggregator** class.  This class allows for execution of an entire group of asserts even if failures occur and after execution to fail.

**Example:**<BR>
`AssertAggregator aggregator = new AssertAggregator();`<BR><BR>
`// If running locally and not generating the report, then this will output the assertion failures to the console.`<BR>
`// It is not necessary to normal execution on jenkins.`<BR>
`aggregator.setConsole(true);`<BR><BR>
`// Class has wrapped assertion methods such that way you write assertions remains the same.`<BR>
`// Any assertion can be converted by simply adding '**aggregator.**'`<BR>
`aggregator.assertThat("Street", actualStreet, equalTo(expectedStreet));`<BR>
`aggregator.assertThat("Full Address", actualFullAddress, startsWith(expectedFullStreet));`<BR><BR>
`// Once all asserts in the group are executed, then trigger the validation.`<BR>
`// Note:  It is necessary to use the Helper class to have any assertion failures written to report`<BR>
`Helper.assertThat(aggregator);`<BR><BR>