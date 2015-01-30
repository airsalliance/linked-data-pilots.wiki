# Recommended Approach for Building Linked Data into Any Information and Referral System

## Database Types in Information and Referral
Relational databases (aka "SQL" in the diagram) tend to be the status quo for how information and referral systems store their agency, site, service and other application data such as user accounts. And increasingly, non-relational databases("Key-Value", "Big Table", "Document" in the diagram) are being used to store this same data.  
![types of databases](https://raw.githubusercontent.com/airs-linked-data/pilots/master/doc/database_types.png)*
Graph databases, (a subset of which are Linked Data [triplestores](http://en.wikipedia.org/wiki/Triplestore) are even less structured, and allow someone with access to easily traverse those linkages.  

## Separation of Public from Private Concerns

Maintaining a triplestore that is bidirectionally synchronized with an operational  relational database has several advantages to converting to Linked Data (RDF/JSON-LD) "on the fly".

 
\*images taken from http://25.media.tumblr.com/tumblr_m7bf8o6H8D1r4xhz2o1_500.png and http://www.cbsolution.net/techniques/ontarget/rsrc/2010-05/relational.png  
\*\*Also check out: http://www.cbsolution.net/techniques/ontarget/databases_relational_vs_object_vs