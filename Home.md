# General Information
cf-metrics is a long missing code coverage tool for Adobe ColdFusion. Since cfusion.jar (core library of Adobe ColdFusion server) is not available as a maven dependency you need to modify project's pom.xml and point it's location. With a help of AspectJ a cf-metrics patch JAR is generated which can instantly be applied to your desired server instance.

# Supported Features
* ColdFusion 8, 9, 10, 11 covered
* CFC components and CFM templates handled
* `<cfscript>` tag with it's content supported
* small footprint on the template execution
* generated JAVA classes size increased by 5% (on average)
* no manual code instrumentation required
* easy to deploy and use (single JAR deployed as a ColdFusion patch)

# Know Limitations
* code coverage does not work with ColdFusion 11 HotFix 4 or above
