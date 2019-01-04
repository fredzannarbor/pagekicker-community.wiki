PageKicker relies on Bash and Python scripts that accept various inputs, runs a processing **pipeline**, and creates books (broadly, multimedia content containers) and some accompanying metadata.

## Scripts

The main script is bin/builder.sh.  To make it more readable, many components are sourced into the scripts at run time.  These files are usually (but not always) stored in scripts/includes.  Some "includes" are also stored in bin/ (this is inconsistent and should be remedied) and some standalone scripts are stored in includes/ (ditto).

## Directory Structure