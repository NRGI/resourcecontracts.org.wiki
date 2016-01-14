#### Sprint 11A

Major Changes

* Implemented Associated Document Workflow, associated documents now pull metadata info from the parent contract [#624](../issues/624)
 * OCID generation for main contracts and associated documents [#583](../issues/583)
* Contracts Import template includes all the metadata fields [#585](../issues/585)
* Mturk Interface and process improvement as per the proposed [workflow](https://github.com/NRGI/resourcecontracts.org/wiki/Mechanical-Turk-Workflow) [#632](../issues/632)
 * Auto-email when the Mturk balance gets below $50 [#549](../issues/549)
 * Setup MTurk HIT price to 30 cents [#608](../issues/608)
* Setup new CMS editor for subsite pages [#619](../issues/619)
* Contracts CSV download now includes all the fields and annotations if selected [#607](../issues/607)
* Subsite UI fixes
 * sorting countries/resources [#663](../issues/663), [#652](../issues/652)
 * PDF/word download visibility based on show-pdf-text option [#674](../issues/674)
 * Links fixes in resource/country pages [#592](../issues/592)
 * Fixed safari bug [#591](../issues/591)
 * Font size change based on the screensize [#545](../issues/545)
 * Other minor UI fixes [#616](../issues/616), [#594](../issues/594)
 * Fixed for multiple contract type [#637](../issues/637)
* API fixes
 * API search query now allows / and other chars [#591](../issues/591)
 * Fixed the API for multiple contract types [#637](../issues/637)
* Data/codelist errors/fixes
 * Resource list fix and 2 resources deleted from the list [#629](../issues/629)
 * Manually fixed pages for annotations for one OLC contract [#572](../issues/572)
 * Changed "corporate" to "company" in disclosure mode [#558](../issues/558) 
* Admin section
 * Enabled text box for "other" in disclosure mode [#558](../issues/558)
 * Enabled text box for "other" in corporate group [#329](../issues/329)
 * Activity logs now hyperlinked to appropriate contracts [#515](../issues/515)
 * Enabled mutliple contract type [#637](../issues/637)
 * Added more mandatory metadata fields [#59](../issues/59)

[See all Sprint 11A issues here](https://github.com/NRGI/resourcecontracts.org/milestones/Sprint%20%2311:%20A.%20Fixes,%20internationalization%20and%20more)

#### Sprint 11B

Major Changes

* Admin
 * Separate commenting feature for metadata and annotations in the admin during data entry process [#101](../issues/101)
 * Configuration updates in the server to fix the large file upload [#718](../issues/718)
 * CSV download enabled in Admin [#676](../issues/676)
 * Bug fixed in Contract Quality issue [#661](../issues/661)
* Mechanical Turk
 * Included localized instructions in HIT transcription page [#553](../issues/553), [#690](../issues/690)
* Metadata related
 * Added new metadata Land Matrix ID and Land Matrix Page for OLC only [#684](../issues/684)
 * Added new metadata Note (Description) to describe the contract [#605](../issues/605)
* Subsite fixes
 * Few metadata fields hidden from OLC site [#684](../issues/684)
 * Land Matrix ID and Land Matrix Page displayed in the subsite for OLC only and also updated the CSV download to include the Land Matrix ID and Page [#684](../issues/684)
 * Note (Description) field displayed in the contract view and contract summary page [#605](../issues/605)
 * Added reset button in the Advanced search to remove the selections if any [#333](../issues/333)
 * Message updated in case of system down [#547](../issues/547)
 * Updated the mobile view for the contract view page [#689](../issues/689)
 * Minor UI fixes like comma [#699](../issues/699)
 * OLC frontpage image/style finalized and fixed [#479](../issues/479)
 * Js optimized in contract view page [#485](../issues/485)
* API fixes
 * Updated API to include Land Matrix ID and Deal Number [#684](../issues/684)
 * Updated API to include the Note field [#605](../issues/605)
* Data fixes
 * Contracts with no document type mentioned now tagged as Contract [#707](../issues/707)


#### Sprint 12

Major Changes

* Admin
    * Metadata Commenting UI updated from popup to inline [#566](../issues/#566)
    * Annotation related
        * Fixed showing incorrect page number when visiting an annotation link. [#711](../issues/#711)
        * Annotation module improved to support linking annotation to multiple pages[#694](../issues/#694)
        * Section field added in annotation.[#694](../issues/#694)
        * Fixed annotation selection box cut off issue. [#693](../issues/#693)
        * Annotation popup shown when user click on annotation links.  [#584](../issues/#584)[#471](../issues/#471)
        * Annotation box cut off issue fixed.   [#568](../issues/#568)
        * OCR text removed from annotation list in contract view page. [#567](../issues/#567)
        * Migration of existing annotation list for section and parent annotation
        * Html5 spellcheck added in annotation editor box. [#291](../issues/#291)
        * Listed missing annotation on left side of contract view page [#563](../issues/#563)
        * Added "publish all" button to annotators [#360](../issues/#360)
    * Added Logging for MTurk API calls. [#672](../issues/#672)
    * Added Contract Year as Metadata category [#695](../issues/#695)
    * Changed the label Project Title to Project Name. [#712](../issues/#712)
* API 
    * Changes in API which rename field name of metadata, changes the data type of metadata as per recommendations
    Improving searchability. [Labels :Metadata Model Review](https://github.com/NRGI/resourcecontracts.org/issues?q=label%3A%22Metadata+-+model+review%22+is%3Aclosed)
    * Dealing with spelling mistakes ,word suggestion using fuzzy matching.
    * Improvement in fulltext search - "AND" as default operator, use of "" wraps certain tokens to signify phrase, | signifies as OR operation between tokens and + signifies AND operation, * signifies a prefix query
* Subsites 
    * Updates in subsites as per change in API metadata model
    * Annotation UI popup and page no fixes.
    * Minor Fixes in subsite
    * Changed the PDF loading message.
    * Changes in subsite to improve searchability. 
* Prepared Docker for country site [#744](../issues/#744)