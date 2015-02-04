# Each Pilot Site's Tasks 

*tasks performed in sequential order, but each pilot can feasibly start at a different time, and it will still work

## 1. Make a fictitious, sample Linked Data set publicly available of the minimum viable subset of data elements
  * The minimum viable subset will consist of ~20 elements chosen from the [full AIRS Linked Open Vocabulary](https://raw.githubusercontent.com/airs-linked-data/lov/master/docs/airs_vocab.png).  

The subset is:

    1. Site: hasAddress (Agency Site Location - postal code ZIP Code - geography -geocoding)
    2. SiteService: hasTaxonomyCode (Need - AIRS Taxonomy)	
    3. Agency: hasFEIN (Agency Employer ID)
    4. Agency: vcard: organization-name (Agency Name)
    5. Service: dct: title (Service Name) (this is not in the vocab and must be added)		
    6. Site: dct: title (Site Name)	
    7. SiteService: airs:servesGeographicArea (Service Area - FEMA code, county, province)
    8. **had a duplicate, so we can assign another here	
    9. Service:dct:description	
    10. SiteService airs:opensAtTimes (Open Hours)	
    11. SiteService: airs:requiresGeneralEligibility
    12. SiteService: airs:hasApplicationProcess	
    13. SiteService: airs:hasGenderRequirement	
    14. SiteService: airs:requiresDocument	
    15. **had a duplicate, so we can assign another (probably taxonomy description)
    16. SiteService: airs:hasLanguageAvailability	
    17. SiteService: vcard:hasTelephone (telephone #)
    18. SiteService: airs:hasInternetResource	
    19. SiteService: hasAgeRequirement - without/independent of gender (this is not in the vocab and must be added)
    20. SiteService: structuresFees							
  * The fictitious data set will contain 3 agency records.  Two of them should be complex with multiple sites, services, and siteservices.  1 of them will have just one site, one service, and one siteservice.
  * Actual data can be used instead of fictitious data, if that is preferred, but note that this data will be public and freely accessible, and will become stale, since we don't expect this to be updated (though it could be)
  * Leave this up permanently for newcomers to test against
  * Note in the sample data's descriptive text, that it is fictitious and/or stale data, and only to be used for test purposes.
  * If the new Linked Data set deviates from the AIRS Linked Open Vocabulary by using a different formats for the same concept (such as Open Hours), indicate which AIRS vocabulary terms are equivalent to the deviating new pilot vocabulary terms.

## 2. Put a web query tool in front of the fictitious data set
  * The web query tool is called a "SPARQL endpoint"
  * Try querying the other pilots' Linked Data sets (get some taxonomy codes for a SiteService, play with inferencing, etc.)

## 3. Put a complete copy of the fictitious Linked Data set behind the shared Pilot [Gateway "Light"](https://github.com/airs-linked-data/gateway/wiki/Gateway-Protocol-%22Light-Version%22-Requirements)
  * url to be provided
  * so all traffic to the second, non-public fictitious data set will have to pass through the shared Gateway "Light"
  * Gateway Light just uses usernames and passwords, so we'll share these passwords out to each pilot site.
  * Leave this up for newcomers to test against

## 4. Put a web query tool in front of the Gateway Light protected second fictitious data set from #3
  * The web query tool is called a "SPARQL endpoint"
  * Try querying the other pilots' Gateway Light protected second fictitious data sets (get some taxonomy codes for a SiteService, play with inferencing, etc.)

## 5. Make a subset (~20 records) of the operational (live) I&R resource data set available as a third Linked Data Set and place that behind the shared Gateway Light
  * this can be on-the-fly mapping to the operational relational database 
  * or it can be a migrated data set

## 6. Put a web query tool in front of the Gateway Light protected operational data subset from #5
  * The web query tool is called a "SPARQL endpoint"
  *Try querying the other pilots' Gateway Light protected operational data subsets (get some taxonomy codes for a SiteService, play with inferencing, etc.)

End of Pilot

After the Pilot, we'll explore using Gateway Full and complete data sets.

