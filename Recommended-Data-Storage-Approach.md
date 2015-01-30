# A Recommended Approach for Building Linked Data into Any Human Services Information and Referral System

## Background - Database Types
Relational databases (aka "SQL" in the diagram) tend to be the status quo for how information and referral systems store their agency, site, service and other application data such as user accounts. And increasingly, non-relational databases("Key-Value", "Big Table", "Document" in the diagram) are being used to store this same data.  
![types of databases](https://raw.githubusercontent.com/airs-linked-data/pilots/master/doc/database_types.png)
Graph databases, (a subset of which are Linked Data [triplestores](http://en.wikipedia.org/wiki/Triplestore) are even less structured, and allow those with access to easily traverse those linkages.  

## A Model for Separation of Public from Private Data
![operational triplestore overlap](https://raw.githubusercontent.com/airs-linked-data/pilots/master/doc/operational_triplestore_overlap.png)

###Goals
* Linked Data Triplestore should ideally completely available and explorable by the public (though there may be usage terms according to the policies of the particular I&R system)
* Partner agencies of the I&R may want to extend the Linked Data describing them.  This could be updated directly in the I&R triplestore, or linked to the partner agency's own triplestore.

###Advantages

Maintaining a triplestore that is bidirectionally synchronized with an operational  relational database has several advantages to converting to Linked Data (RDF/JSON-LD) "on the fly" with no triplestore.

 * less processing power to provide Linked Data if there is a persistent triplestore, versus on the fly
 * additional capabilities arise by having a committed Linked Data triplestore, such as the ability to have partner agencies directly update the triplestore with the [SPARUL](http://en.wikipedia.org/wiki/SPARUL) protocol.
 * operational database with user accounts and client personal identifying data isn't compromised by being opened to the public
 * external partner contributed expansion data elements do not affect the operational database
 
\*images taken from http://25.media.tumblr.com/tumblr_m7bf8o6H8D1r4xhz2o1_500.png and http://www.cbsolution.net/techniques/ontarget/rsrc/2010-05/relational.png  
\*\*Also check out: http://www.cbsolution.net/techniques/ontarget/databases_relational_vs_object_vs