There are two major components of the current PageKicker architecture:

1.  Bash and Python scripts that accept various inputs, run a processing **pipeline**, and create books (broadly, multimedia content containers) and the accompanying metadata.
2.  A Magento store that handles customer data, product information storage, most business rules, e-commerce, and document delivery.  Customers can submit inputs and download products via webforms in the store and via custom Android and iOS apps.

##The Pipeline

There are two main scripts -- create-catalog-entry.sh and builder.sh -- plus many helper scripts.  To make these two major scripts more readable, many components are sourced into the scripts at run time.  These files are usually (but not always) stored in scripts/includes.  Some "includes" are also stored in bin/ (this is inconsistent and should be remedied) and some standalone scripts are stored in includes/ (ditto).

### create-catalog-entry.sh

The most important thing to understand about this script is that **it creates the metadata for the book,** _not the book itself._ In fact, in the PageKicker system, the primary act of original invention is creating the metadata.  Once the book specifications have been created, the book building script (builder.sh) simply does its best to build a book that matches those specifications as well as possible.

The script begins by getting configuration information from ../conf/[config.txt](https://github.com/fredzannarbor/pagekicker-community/wiki/config.txt)

It initializes logging and timestamp then assigns a unique SKU to the product that is being built by reading the "next" SKU from a flat file.  At present there is no automatic way to prevent different installations from creating identical SKUs.

Next it reads a bunch of default variable values from includes/set-variables, then begins looping over the command-line parameters.  This parameter processing logic is drawn from a reliable source (Greg's Bash FAQ?) and has proven to be very robust.

Every catalog creation job has its own uuid, either assigned at the command line or produced here.


##The Store
