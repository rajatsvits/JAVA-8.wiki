1.  We know java code compiles .class files and those class files have to be loaded in the virtual machines. Java uses **classpath**. Classpath is essentially a set of locations that java uses to load its class files. Classpath can be a set of directories or databases or server locations. The best practice is to set the classpath locally when we run the application  
2. Compile java code use javac -d classes -sourcepath src PATH
3. set classpath=CLASSPATH
4. If we want to rin it without setting the classpath then we can use 
java -cp CLASSPATH CLASS LOCATION
5. You can use the below command to create the jar file. 
jar -cvf CLASSNAME/DIRECTORY CLASS LOCATION
6. We can delete the classes using the del command.
7. Not if we move the helper.jar and delete the helper. the class file we will get ClassNotFoundException. We need to specify the location.
java -cp classes:lib/helper.jar com.Pluralsight.Main
8. Java stores core files in rt.jar
9. ext directory [ext=extention]: it contained jar files that are not part of the core libraries 
10. There are two extension directories one used by java SDK and one used by java runtime. 
11. We have a bootstrap class loader is to load the bootstrap class.
12. Bootstrap classes are the main classes that make up the java runtime. So it's the bootstrap class loader that loads the class from rj.jar 
13. We can override the bootstrap class. Type java -X
14. Basic java console application we will get three classloaders: <br>
 a. Application class loader ACL: Load your classes and any classes loaded from the classpath site: written in java.<br>
 b. Extention class loader ECL: loads from the extension directory: written in Java<br>
 c. Bootstrap class loader BCL: In oracle java, VM is written in C. <br>
JAVA 8 only: <br>
- Process: The VM will ask ACL to load a class, and ACL delegates, and it will delegate the ECL then delegate the BCL.
- Each class loader will check if it's previously loaded the class and if it has it will return the same class it had cache the class. So in this case we only get one instance of the class in the memory. So the class type for the class is essentially a singleton.
![Delegate classloader](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Delegate%20Find%20the%20hierarchy%20in%20classloader.png)
![](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Screenshot%202021-09-11%20at%201.32.34%20PM.png)
![](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Screenshot%202021-09-11%20at%201.40.25%20PM.png)

15. JAVA 11:  Core classes are store not store in rt.jar instead they are modularised. 
16. Extention classes are gone instead we have platform classes 
- platform class includes java.complier , java.covar or java.xml.bind package these used be in extension class loader.

![](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Screenshot%202021-09-11%20at%202.34.04%20PM.png)

Note: we can't display the same delegation which we could in java 8

![](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Screenshot%202021-09-11%20at%202.35.15%20PM.png)

17. Java11: we can't replace things in the core classes. 
Java11 has a check that packages aren't split across modules.
Ex: we had a class in java.lang package will fail because it can be inside only in one module. 
17. We can't print the URL of the files anymore in java11 as it was not documented before and we used URLClassLoader but not it just Classloader

![](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Screenshot%202021-09-11%20at%202.44.19%20PM.png)

19. Use java --list-modules: this command list the modules. It is store in jmod directory.
19. Use tool called jmod ../bin/jmod MODULE_NAME to print classes inside the module

![](https://github.com/rajatsvits/JAVA-8/blob/master/images/Understanding%20java%20VM%20class%20loading%20and%20reflections/Basic%20of%20class%20loading/Screenshot%202021-09-11%20at%203.23.27%20PM.png)