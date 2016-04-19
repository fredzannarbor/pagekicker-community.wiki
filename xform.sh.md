**xform.sh** is a handler program found in bin/ that transforms (xforms) xml input from webforms into shell commands such as "create catalog entry", "add robot", or "build book". 

Syntax:

`bin/xform.sh $xmlbasedir $xmlfilename`

example:  

`bin/xform.sh /absolute/path/to/xmldir/no/slash filename.xml`

The structure of the xml file is described here.

xform can be invoked from the command line.

xform can also be invoked by cron or incron jobs.

