**xform.sh** is a handler program found in bin/ that transforms (xforms) xml input from webforms into shell commands such as "create catalog entry", "add robot", or "build book". 

Syntax:

`bin/xform.sh $xmlbasedir $xmlfilename`

example:  

`bin/xform.sh /absolute/path/to/xmldir/no/slash filename.xml`

The structure of the xml file is described here.

xform can also be invoked by cron or incron jobs. incron is a file-system-based version of cron that triggers activities when changes are observed in file system, e.g. files are created or modified.  When a user submits a form in PageKicker that was created via the Webforms extension, an xml file is created in media/webforms/xml. incron observes the file being created and kicks off xform.sh which handles the xml file and kicks off the appropriate PageKicker script.  Each xml file has an id number which is what xform uses to figure out which script to run.

xform can be invoked from the command line for testing purposes.

