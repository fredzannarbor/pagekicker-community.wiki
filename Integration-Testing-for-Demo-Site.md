This [PageKicker github repository](github.com/fredzannarbor/pagekicker-community) is synchronized with the [staging](https://staging.pagekicker.com/index.php/workbench) and [production](https://www.PageKicker.com/index.php/workbench) versions of the Add to Catalog form on the PageKicker website.  Any changes made to the open source master will be available to users of the demo server at PageKicker.com.

The work flow is:

* pull request to master on github is approved
* FredZ issues git pull origin master from staging-pagekicker-community on PageKicker.com server
* integration testing
* FredZ issues git pull origin master from production-pagekicker-community on PageKicker.com
* verification

Next order of business is to synchronize the scripts used by the demo catalog so that new builds use the latest master.  