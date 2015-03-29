JSP syntax cheatsheet: http://ndpsoftware.com/JSPXMLCheatSheet.html

Student staff can submit forms, but  they can't be marked as absent via the mobile app. This is intentional, but take note of it.

Early checkouts have the same grading penalty as tardies.

The 30+ min tardy changing to absence rule is no longer in effect.

See this page for the distinction between Calendar.roll and Calendar.add: http://stackoverflow.com/questions/2504141/calendar-add-vs-roll-when-do-we-use-it

DELETE  v1_User WHERE email  = 'netid@iastate.edu'

##Setting up your dev environment
Install [Eclipse](eclipse.org/downloads/)  
Set up Eclipse for GAE [development](https://developers.google.com/appengine/docs/java/tools/eclipse)  
Under window > preferences, search for "compiler" and set the compiler compliance level to 1.6.  
You may need to install JDK 6 and set preferences > java > Installed JREs to JDK 6.  
I ran into a problem with the jdk vs jre, but this [SO answer](http://stackoverflow.com/questions/13938995/google-app-engine-jsp-cant-deploy-java-lang-runtimeexception-cannot-get-the-s) helped.

###JRE version is 1.6.0; 1.7.0 or later is needed to run Google Plugin for Eclipse
Three things to check:  
Make sure eclipse.ini has the -vm flag set to the right JDK. For instance, mine is  
-vm  
/usr/lib/jvm/java-7-openjdk-amd64/bin/java  
  
Check the Java Build Path in Eclipse properties for the project and make sure the JRE System Library is java-7.  
  
Check that the Java Compiler for the project is set to 1.7