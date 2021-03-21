Cause a failure on purpose
```
AssertJUtil.fail("Data not provided");
```

Common assertions to ensure valid value
```
AssertJUtil.assertThat("aaa")
  .as("Is Not Blank").isNotBlank()
  .as("Is Not Empty").isNotEmpty();
```

Regex examples
```
AssertJUtil.assertThat("anything")
  .as("wildcard test").matches(".*")
  .as("non-matching regex").doesNotMatch("aaa.*");
```

String parse to date for comparison
```
AssertJUtil.assertThat("01/01/2021")
  .as("Date Equal To")
  .is(AssertJCondition.dateEqualTo("01/01/2021", "MM/dd/yyyy"));
```

BigDecimal example
```
BigDecimal actual = new BigDecimal("5");
BigDecimal expected = new BigDecimal("5.00");
AssertJUtil.assertThat(actual).as("BigDecimal Equal To").isEqualByComparingTo(expected);
```

Ignoring expected objects null fields
```
Integer expectedInteger = 10;
AssertJUtil.assertThat(actualInteger).as("Integer match").is(AssertJCondition.isEqualToIgnoringNullFields(expectedInteger));

AssertJUtil.assertThat(actualObject).as("Object match").isEqualToIgnoringNullFields(expectedObject);
```

Aggregation of failures
```
CustomSoftAssertions softly = new CustomSoftAssertions();
softly.assertThat("aaa").isNull();
softly.assertThat("bbb").isEqualTo("ccc");
softly.assertAll();
softly.assertAll();
```

When there is no "not" assertion that you want to do, then the following is a workaround
```
CustomSoftAssertions softly = new CustomSoftAssertions();
softly.expectFailure().assertThat(5000).as("Assertion is supposed to fail").isEqualTo(400);
softly.assertExpectedFailure();
```