### What are Aliases
In the framework, an alias is a convention that can be used to reference the same test data field in multiple places in the test data source (XML but can be applied to other types.)  

### Why would you use an Alias
For GUI tests, aliases will be resolved each time it is used in the code.  This may be used to shared information across page objects in the test data instead of passing variables between page objects that is based 
on the current run-time value.

For API tests, aliases are only resolved once upon loading the resource.  So, this is mainly to make the test data more maintainable.  

An example of this is if you need to generate certain dynamic data at runtime like the current date.
