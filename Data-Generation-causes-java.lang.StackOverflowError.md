**Error:**  java.lang.StackOverflowError<BR>
**Problem:** The DataGenerator class does not support recursive objects.<BR>
**Solutions:**<BR>
1)  Manually create the XML if class is simple<BR>
2)  Skip the recursive objects<BR>

**Example of class with recursive objects:**  com.ebay.ecg.api.spec.v1.schema.ad.Ad<BR>
**Issues with Ad:**  PropertyGroup is recursive.  Ad has PriceOptions & ExtendedInfo.  PriceOptions has list of PropertyGroup.  ExtendedInfo has list of PropertyGroup.<BR>
**Solution for Ad class:**<BR>
`public class SearchAdsDO extends CapiDomainObject {`<BR>
&nbsp;&nbsp;`RequestParameters request;`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`@MetaData({`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`@Data(fieldClass = Ad.class, fieldName = "extendedInfo", skip = true),`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`@Data(fieldClass = Ad.class, fieldName = "priceOptions", skip = true)`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`})`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`private static class RequestParameters {`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Ad ad1;`<BR>
&nbsp;&nbsp;&nbsp;&nbsp;`}`<BR>
`...`<BR>
`...`<BR>
`...`<BR>

**Example Error:**<BR>
`java.lang.StackOverflowError`
	`at sun.reflect.generics.parser.SignatureParser.parseClassTypeSignature(SignatureParser.java:312)`
	`at sun.reflect.generics.parser.SignatureParser.parseFieldTypeSignature(SignatureParser.java:291)`
	`at sun.reflect.generics.parser.SignatureParser.parseFieldTypeSignature(SignatureParser.java:285)`
	`at sun.reflect.generics.parser.SignatureParser.parseTypeArgument(SignatureParser.java:438)`
	`at sun.reflect.generics.parser.SignatureParser.parseTypeArguments(SignatureParser.java:398)`
	`at sun.reflect.generics.parser.SignatureParser.parsePackageNameAndSimpleClassTypeSignature(SignatureParser.java:348)`
	`at sun.reflect.generics.parser.SignatureParser.parseClassTypeSignature(SignatureParser.java:312)`
	`at sun.reflect.generics.parser.SignatureParser.parseFieldTypeSignature(SignatureParser.java:291)`
	`at sun.reflect.generics.parser.SignatureParser.parseFieldTypeSignature(SignatureParser.java:285)`
	`at sun.reflect.generics.parser.SignatureParser.parseTypeSignature(SignatureParser.java:487)`
	`at sun.reflect.generics.parser.SignatureParser.parseTypeSig(SignatureParser.java:190)`
	`at sun.reflect.generics.repository.FieldRepository.parse(FieldRepository.java:52)`
	`at sun.reflect.generics.repository.FieldRepository.parse(FieldRepository.java:42)`
	`at sun.reflect.generics.repository.AbstractRepository.<init>(AbstractRepository.java:74)`
	`at sun.reflect.generics.repository.FieldRepository.<init>(FieldRepository.java:48)`
	`at sun.reflect.generics.repository.FieldRepository.make(FieldRepository.java:66)`
	`at java.lang.reflect.Field.getGenericInfo(Field.java:99)`
	`at java.lang.reflect.Field.getGenericType(Field.java:237)`
	`at datainstiller.data.DataGenerator.getGenericTypeOrString(DataGenerator.java:196)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:305)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:290)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:377)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:308)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:290)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:377)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:308)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:290)`
	`at datainstiller.data.DataGenerator.generate(DataGenerator.java:290)`<BR>
`...`<BR>
`...`<BR>
`...`<BR>
