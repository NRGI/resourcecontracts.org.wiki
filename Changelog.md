#### Sprint 16

* Admin:
 * Re-size & movable annotation box feature added [#882](../issues/882)
 * Annotation bug fixes  [#899](../issue/899), [#910](../issues/910), [#898](../issues/890),[#898]  (../issues/898),
 * Other Minor issues fixes [#911](../issues/911), [#905](../issues/905), [#880](../issues/880), [#894](../issues/894),[#817](../issues/817),[#](../issues/)
 * Localisation on administration back-end interface[#897](../issues/897)
 * Error when downloading word doc from backend [#931](../issues/931)

* Subsites:
 * Design issues on contract view page fixed [#889](../issues/889),[#918](../issues/918),[#900](../issues/900),
   [#900](../issues/900),[#894](../issues/894),
 * Fixing design issues on search and contract detail page [#890](../issues/890)
 * Checkbox added to search field for annotated contact [#891](../issues/891)
 * Displaying search results  [#888](../issues/888), [#610](../issues/610)
 * Appearance for OpenLandContracts on search engine changed [#633](../issues/633)
 * French translations implemented [#909](../issues/909)
 * Refining search for special character for better filtering of results. [#892](../issues/892)
 * Changing "Other" cluster category to "Legal Rules" [#725](../issues/725)
 * Mobile design updated as per new updates  [#896](../issues/896),
 * Minor issues Fixes [#907](../issues/907), [#902](../issues/902), [#912](../issues/912),  [#886](../issues/886), [#885](../issues/885), [#894](../issues/894), [#668](../issues/668),
[#785](../issues/785), [#928](../issues/985), [#915](../issues/915), [#825](../issues/825), [#51](./issues/51)

 

#### Sprint 15
* Admin:
 * New annotation module implemented [#854](../issues/854), [#852](../issues/852)
 * Annotation UI updated  [#791](../issues/791)
 * Annotation bug fixes   [#857](../issues/857), [#856](../issues/856)

* API:
 * Annotation Group list API added 

* Subsites:
 * New annotation module and UI implemented 
 * Annotation bug fixes [#868](../issues/868), [#793](../issues/793), [#858](../issues/858)
 * Social media sharing button [#694](../issues/694),[#265](../issues/265)
 



#### Sprint 14

* Admin
    * Auto-fit the width of the PDF contract to view [#782] (../issues/)
    * Addition of missing pdfs form Migirated OLC contract that was missing last ten pages [#794](../issues/794)
    * Tracking missed imports of annotations and migrating them [#771](../issues/771)
    * Mechanical Turk auto Reset for expired HIT Id [#795](../issues/795)
    * Validate before deleting a user in admin [#834](../issues/834)
    * Document type field changed to mandatory, Contract type field change to non-mandatory in contract form [#776] (../issues/776)
    * Other Minor fixes [#828](../issues/828), [#820](../issues/626),[#820](../issues/807), [#810](../issues/810), [#796](../issues/796), [#814](../issues/814), [#813](../issues/813), [#820](../issues/820),  [3829] (../issues/829) , [626] (../issues/626)	

* API
    * API documnetation updated in Wiki [#804] (../issues/804)
    * File Properties updated in API [#736] (../issues/736)

* Subsites
    * Language and Document type added as a search option in advance search [#709](../issues/709), [#824](../issues/824)
    * Subsite have admin abilities. To add page, change homepage, sidebar image, basic colors [#784](../issues/784)
    * Allow bulk downloads of annotations, in search page, contract view page [#552](../issues/552)
    * Other Minor fixes [#800](../issues/800), [#783](../issues/783), [#691](../issues/691) [#692](../issues/692), [#843](../issues/843)


#### Sprint 13

Major Changes

* Admin
    * Annotation pdf page no edit [#573] (../issues/573)
    * Pages or annexes missing metadata added in admin [#715] (../issues/715)
    * Search by hit id added in Mechanical Turk Interface [#760] (../issues/760)
    * All user have access to "publish all" [#360] (../issues/360)
    * Zoom ui updated [#356] (../issues/#356)
    * Contract view page various bug fixes and improvements [#702] (../issues/702), [#693] (../issues/693),    [#584] (../issues/584), [#578] (../issues/578), [#443] (../issues/443) 

* API 
    * Annotation search feature added in contract view page [#760] (../issues/760)
    * Annotation search result added in text search api [#761] (../issues/761)
    * Annotation id, page_no, type added in contract search api [#760] (../issues/760)
    * API created for annotation bulk download [#552] (../issues/552)

* Subsites
    * Annotation bulk download [#552] (../issues/552)
    * Disclaimer text updated in contract view page and downloaded word file [#638] (../issues/638),[#244] (../issues/244)
    * Subsite seo optimisation [#633] (../issues/633)
    * Metadata, text and annotation link added in search result page [#705] (../issues/705)
    * Pages or annexes missing metadata added in Subsite [#715] (../issues/715)
    * Removed category from metadata in api [#740] (../issues/740)
    * Associated documents (main and siblings contracts) updated in contract view page [#777] (../issues/777)
    * Zoom ui updated [#356] (../issues/356)
    * Contract view page various bug fixes and improvements [#702] (../issues/#702), [#693] (../issues/693), [#584] (../issues/584), [#578] (../issues/578), [#443] (../issues/443), [#761] (../issues/761)

* Databases
    * CSV generation of contract-type and document-type according to codelist to be deleted [#706] (../issues/700)

#### Sprint 12

Major Changes

* Admin
    * Metadata Commenting UI updated from popup to inline [#566](../issues/#566)
    * Annotation related
        * Fixed showing incorrect page number when visiting an annotation link. [#711](../issues/#711)
        * Fixed annotation selection box cut off issue. [#693](../issues/#693)
        * Annotation popup shown when user click on annotation links.  [#584](../issues/#584)[#471](../issues/#471)
        * Annotation box cut off issue fixed.   [#568](../issues/#568)
        * OCR text removed from annotation list in contract view page. [#567](../issues/#567)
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