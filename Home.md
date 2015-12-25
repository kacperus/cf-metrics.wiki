# General Information
cf-metrics is a long missing code coverage tool for Adobe ColdFusion. Since cfusion.jar (core library of Adobe ColdFusion server) is not available as a maven dependency you need to modify project's pom.xml and point it's location. With a help of AspectJ a cf-metrics patch JAR is generated which can instantly be applied to your desired server instance.

# Supported Features
* ColdFusion 8, 9, 10, 11 covered
* CFC components and CFM templates handled
* <cfscript> tag with it's content supported
* small footprint on the template execution
* generated JAVA classes size increased by 5% (on average)
* no manual code instrumentation required
* easy to deploy and use (single JAR deployed as a ColdFusion patch)

# Know Limitations
* code coverage does not work with ColdFusion 11 HotFix 4 or above

# Installation
In the past cf-metrics.jar was available for download. This turned out to be problematic for various reasons. Currently the best is to prepare the patch JAR with desired JAVA & CF version on your own to make it sure it will run on your environment without any troubles. Instruction of how to proceed can be found below.

## Building the patch JAR
cf-metrics consists of two modules:
* cf-code-coverage - contains aspects and helper classes for preparing Adobe ColdFusion patch (JAR)
* cf-client - a CFML client for presenting code coverage statistics (viewer)

### Building the project
1. edit the pom.xml of cf-code-coverage module
2. set the "cfusion.version" property to a proper value (e.g. 11)
3. set the "cfusion.jar.location" property (must point to a cfusion.jar location of your local ColdFusion distribution)
4. set the "java.version" and specify Java version to use for compilation (e.g. 7)
5. build the maven project `mvn clean package`

### Deploying the JAR file
Once build the patch JAR should be put into "{cf_fusion.dir}/lib/updates" directory. Restart the server and code coverage should be enabled since now on. The following line in should be printed into server logs during startup: `ColdFusion Code Coverage enabled". That's it!

Note:
Be aware that if you're using **"Trusted cache"** or **"Save class files"** then you have to navigate to your administration panel and make use of the **"Clear Template Cache Now"** button. This is required as the CFM templates got instrumented the moment they are transformed into JAVA.

![alt tag](http://wiki.cf-metrics.googlecode.com/git/images/cf-admin-trusted-cache.png)

Cleaning the compiled templates cache can be also done manually by removing all content from {cf_server.dir}/wwwroot/WEB-INF/cfclasses directory.