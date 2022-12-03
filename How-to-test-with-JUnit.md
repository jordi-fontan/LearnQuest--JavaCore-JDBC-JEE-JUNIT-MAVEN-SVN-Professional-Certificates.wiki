
![imagen](https://user-images.githubusercontent.com/63612112/205440828-61bae38f-449a-4f64-8c79-8ac41bdb3e24.png)

***

 JUnit can be  from http://junit.org. 
To use JUnit, we need to add its JAR file in our classpath. 

Rational tools include JUnit out of the box, which provides a wizard to help build the test class. 
Often if JUnit is not already in the build path there will be a link to edit.
 
### Fixtures (setup)

Let's look at this example test class. Tests methods do not need to be public.

 @BeforeEach method should be executed before each test and after each method should be executed after each test, 
and then before all method should be executed before all@tests and 

after all would be after all @ tests. 

This is how what tests would looks and you would say you do a annotation before your actual method and then it would make it void and you would give it the name of your test. This would be our setup method for each test, because it's a before each test or before each annotation, and then we're going to system out print line before each and same thing  for after each and before all would go before everything.
***

![imagen](https://user-images.githubusercontent.com/63612112/205440909-bf12837a-69d3-4c96-9807-98f3917bd3eb.png)


***

** ** Now an important note, is that before all and after all must be static and then your test can be written and then you can have multiple**
**tests in a testing class ** **

***

![imagen](https://user-images.githubusercontent.com/63612112/205441021-f527a7e8-c674-4c88-83a8-f302225b80c1.png)


***

### How to test with JUnit an overview.  (guidelines)

First steps first we need to write a test class and starting in JUnit 4 you can use simple annotations to define your JUnit class for
now just know this, wizard does a lot here anyway.

 It adds fixtures to set up your test environment optional, the app before each and after
each run before and after every test method and again this is reiterating that before all and after all, run one time before such after all tests
methods in the test class, and then you can add a series of test methods.

 @Test annotates test methods, your test methods will fail by default, and then methods must be void with no parameters. 

How to test with JUnit the source file. 

_**Annotations are convenient but things can get disorganized if you aren't careful, we suggest the following guidelines.**_

 Your class is tested by your class test. In other words let's say we had a person class that we were trying to test it would be person test.
 Then, target class test is in the same package as target class.
 If we were testing a person class again we would be in the same package as our person class. Then use separate source folders for target and test code. 
There was source for where your person class would be or we're calling a target class, and then do a test source as your source folder for
target class test.
 This allows you to test package private methods when necessary yet still keep target and test code separate. 
***
![imagen](https://user-images.githubusercontent.com/63612112/205441251-6e37611f-6fc0-427e-86ea-412ff889212c.png)


***

Now, you only need to create the new package and source file. It would look similar to this, we have testing example and then we have
our system library, and this was made in eclipse. 





We have our source file com that interior dot student students @javatestcom.studentstest. These would end up in the same package they are
however separate classes, and that way it keeps it organized you know
your tests are and your test source folder
and you know where your source code is which is
in your new source folder. How to test with
JUnit tests class? Create a new JUnit test case. This is what the wizard
would look like. Then provide the class name and package for the test class. Choose New JUnit Jupiter
tests right here. Then you can optionally
provide the name of the target class or
class under test and here you will see
how many methods are inside of your student
class or person class or employee class and will then generate that
many test methods. 
***
![imagen](https://user-images.githubusercontent.com/63612112/205441334-6a859392-d575-4d5f-81f9-58e7a1b06435.png)

***

Before all will have no functionality but it will go ahead and generate
those test methods. Further into this wizard we can then begin to manipulate what methods we
want to test and we will begin talking about that in the next video and I'll see you there.

![imagen](https://user-images.githubusercontent.com/63612112/205441352-02480775-e706-4aa7-ae49-289f4dade1b4.png)
