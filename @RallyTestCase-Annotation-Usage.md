Excerpt from the core framework Global.java file: 

private static String rallyTestSet=null;  
private static String rallyBuild=null;  
private static String rallyBuildNotes=null;  

rallyBuild is automatically picked up from Jenkins and provides the Jenkins build number to the Rally reporting if no specific Rally build number is provided. Using the Rally Build number from Rally itself is helpful for companies who are more tightly integrated with Rally than many of our current projects are. Providing the Jenkins build # allows us to look up the specific Jenkins execution run and examine the results in greater detail. 

rallyTestSet can be automatically picked up from Jenkins if properly configured. This will prompt the user at runtime to enter a specific Rally Test Set number. Test results will be reported associated with the entered test set. If no test set is passed in, the value will be null. Rally will record the result to the test case, but the result will not show to any particular test set. 

Test cases may be annotated with any of the variations of "@RallyTestCase" illustrated below:

@RallyTestCase(TestCases = "TC42436,TC35837")
@Test()
public void MultipleTestCasesOnly(){

This allows one TestNG test method to report to multiple Rally test case numbers.

@RallyTestCase(TestCase = "TC42436")
@Test()
public void TestCaseOnly(){

This syntax allows passing in one test case number easily.