#FAQ
## What is the AspecJ used for?
AspectJ is used to modify some of the core cfusion.jar classes responsible for cfm templates compilation.

## Class not found exception: org.aspectj.lang.NoAspectBoundException
The tool relies on AspectJ and requires the aspectjrt.jar to be present on the CF server class path. It's not included in the patch jar file and has to be provided separately.

## Is it safe to use it on production environments?
Well, it shouldn't cause any troubles but it's not recommended. There is no guarantee it won't brake something as my intention was to use it on staging and QC environments for testing purposes only. Cases where ridiculously long ColdFusion templates (or components) generated too long JAVA byte code during template compilation phase. 

## Plans for the future?
1. Make it work with ColdFusion 11 HotFix 4 and above
2. I would love to create an Eclipse plugin which would show live code coverage of your local or remote server. Any contribution is more than welcome here! :)