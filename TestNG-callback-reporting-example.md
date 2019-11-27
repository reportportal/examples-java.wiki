## TestNG callback reporting example

Usage of callback reporting is represented in [this](https://github.com/reportportal/examples-java/blob/callback-examples/example-testng-logback/src/main/java/com/epam/reportportal/example/testng/logback/callback/CallbackReportingTest.java) test class.  

Basic steps to use callback reporting feature in your test classes:  
  
You can either provide storage for retrieved TestItemLeaf like in [JUnit4 example](https://github.com/reportportal/examples-java/wiki/JUnit4-callback-reporting-example) or send requests right after each test method execution using the TestNG @AfterMethod annotation passing ITestResult as an argument to a marked method.