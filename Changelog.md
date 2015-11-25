#### Sprint 11A

Major Changes

* Implemented Associated Document Workflow, associated documents now pull metadata info from the parent contract [#624](../issues/624)
 * OCID generation for main contracts and associated documents #583
* Contracts Import template includes all the metadata fields #585
* Mturk Interface and process improvement as per the proposed [workflow](https://github.com/NRGI/resourcecontracts.org/wiki/Mechanical-Turk-Workflow) #632
 * Auto-email when the Mturk balance gets below $50 #549
 * Setup MTurk HIT price to 30 cents #608
* Setup new CMS editor for subsite pages #619
* Contracts CSV download now includes all the fields and annotations if selected #607
* Subsite UI fixes
 * sorting countries/resources #663, #652
 * PDF/word download visibility based on show-pdf-text option #674
 * Links fixes in resource/country pages #592
 * Fixed safari bug #591
 * Font size change based on the screensize #545
 * Other minor UI fixes #616, #594
 * Fixed for multiple contract type #637
* API fixes
 * API search query now allows / and other chars #591
 * Fixed the API for multiple contract types #637
* Data/codelist errors/fixes
 * Resource list fix and 2 resources deleted from the list #629
 * Manually fixed pages for annotations for one OLC contract #572
 * Changed "corporate" to "company" in disclosure mode #558 
* Admin section
 * Enabled text box for "other" in disclosure mode #558
 * Enabled text box for "other" in corporate group #329
 * Activity logs now hyperlinked to appropriate contracts #515
 * Enabled mutliple contract type #637
 * Added more mandatory metadata fields #59

[See all Sprint 11A issues here](https://github.com/NRGI/resourcecontracts.org/milestones/Sprint%20%2311:%20A.%20Fixes,%20internationalization%20and%20more)


 

 