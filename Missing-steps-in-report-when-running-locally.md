When running all tests on your local machine, you may notice that steps are missing in the report.

**Cause**:  The local package is not being compiled to weave the steps using AspectJ<BR>
**Solution**:<BR>
1. Go to Edit Configurations for the application being run<BR>
2. Remove any configurations before launch. (There probably is a make configuration.)<BR>
3. Add new configuration "Run Maven Goal" with Command Line set to "clean package"<BR>
4. Run the application again and it will be built & weaved with the steps<BR>