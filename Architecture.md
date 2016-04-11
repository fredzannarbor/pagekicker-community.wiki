There are two major components of the current PageKicker architecture:

1.  Bash and Python scripts that accept various inputs, run a processing **pipeline**, and create books (broadly, multimedia content containers) and the accompanying metadata.
2.  A Magento store that handles customer data, product information storage, most business rules, e-commerce, and document delivery.  Customers can submit inputs and download products via webforms in the store and via custom Android and iOS apps.

##The Pipeline

There are two main scripts -- create-catalog-entry.sh and builder.sh -- plus many helper scripts.  To make these two major scripts more readable, many components are sourced into the scripts at run time.  These files are usually (but not always) stored in scripts/includes.  Some "includes" are also stored in bin/ (this is inconsistent and should be remedied) and some standalone scripts are stored in includes/ (ditto).

### create-catalog-entry.sh

The script begins by getting configuration information from ../conf/
[config.txt](https://github.com/fredzannarbor/pagekicker-community/wiki/config.txt)


##The Store
