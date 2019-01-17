**This page is no longer updated! Go to the [B2SHARE releases page](https://github.com/EUDAT-B2SHARE/releases) for more latest release information**
***

# B2HARE version 1.7.0
Released 2016-01-29

Add support for the Aalto University project metadata template.

### Changelog

[#819] (../issues/819) Add new community/domain for the Aalto University project


***


# B2HARE version 1.6.2
Released 2015-11-18

Overview
--------
Release 1.6.2 is a maintenance release preparing for only allowing authentication via B2ACCESS.

Detailed Changelog
------------------
[#796] (../issues/796) Re-direct B2SHARE users registered in B2SHARE to register in B2ACCESS upon login.

[#795] (../issues/795) Remove/hide user registration


# B2HARE version 1.6.1
Released 2015-09-30

Overview
--------
Release 1.6.1 is a bug fix release. It also enables login in via B2ACCESS again.

Detailed Changelog
------------------
[#790] (../issues/790) Show on login page if a user is logged in

[#786] (../issues/786) B2Access / googleauth

[#774] (../issues/774) Remove service description text from front page

[#758] (../issues/758) Add RDA user as RDA administrator

[#738] (../issues/738) search: repeated title and description in search results

[#737] (../issues/737) b2deposit: "biodiversity" and "biomedical research" form not generated

[#696] (../issues/696) Login links between B2SHARE and B2ACCESS

[#539] (../issues/539) Metadata exports do not work


# B2HARE version 1.6
Released 2015-09-02

Overview
--------
Release 1.6 features embargo functionality and editable metadata together with serveral bug fixes.

Detailed Changelog
------------------

[#752] (../issues/752) Improved security

[#745] (../issues/745) Remove "Community" link from home page

[#719] (../issues/719) OAI-PMH: "Resource Identifier" should be the PID

[#663] (../issues/663) Cannot run `inveniogc`

[#657] (../issues/657) Faceted search gone

[#646] (../issues/646) Merge invenio 2.0.x (latest maintenance) branch in B2SHARE

[#586] (../issues/586) 'Resource type' saved in wrong MARC field

[#173] (../issues/173) Depositions by a specific user

[#123] (../issues/123) Embargo feature


# B2HARE version 1.5
Released 2015-07-07

Overview
--------
Release 1.5 contains Role-Based Access Control and serveral bug fixes.

Detailed Changelog
------------------

[#712] (../issues/712) Production-server bibsched not processing bibupload

[#695] (../issues/695) b2deposit: GET /api/records does not work

[#693] (../issues/693) b2deposit: add functional tests for the REST API

[#677] (../issues/677) b2deposit: fix REST API documentation on wiki page

[#670] (../issues/670) Make travis run (only) the B2SHARE tests

[#667] (../issues/667) Deny uploading empty files via REST API 

[#664] (../issues/664) The admin interface does not work

[#660] (../issues/660) b2deposit: improve checksum tests.

[#658] (../issues/658) B2Share guide is having old interface

[#552] (../issues/552) RestAPI: Remove the existing deposition folder

[#532] (../issues/532) File deletion by data manager

[#530] (../issues/530) Role-based access control


# B2HARE version 1.4.2
Released 2015-06-02

Overview
--------
Release 1.4.2 is a pure bug fix release.

Detailed Changelog
------------------
[#652] (../issues/652)  Global search not working because of missing Bibindex

[#651] (../issues/651)  RDA "date" field should accept only date format

[#649] (../issues/649)  Dead link to FAQ

[#647] (../issues/647)  Clean and document vagrant install process

[#645] (../issues/645)  "Alternate Identifier" metadata field not showing

[#628] (../issues/628)  B2Share oai identfier change in production

[#595] (../issues/595)  Checksums in B2SHARE

[#177] (../issues/177)  The "similar records" feature always reports "Your search did not match any records. Please try again."



# B2HARE version 1.4.1
Released 2015-05-13

Overview
--------
Release 1.4.1 includes the new EUDAT2020 graphics design and several bug-fixes.

Detailed Changelog
------------------

[#636] (../issues/636) No marcxml metadata for OAI-PMH (bugfix)

[#635] (../issues/635) Uploading sometimes not working (bugfix)

[#634] (../issues/634) Search bar text field too narrow (bugfix)

[#625] (../issues/625) REST API: Need to fix moved model in invenio2 (bugfix)

[#624] (../issues/624) Update graphics design for EUDAT2020



# B2HARE version 1.4
Released 2015-04-29

Overview
--------
Release 1.4 upgrades B2SHARE to support Invenio 2.0.1. Support for authentication via B2ACCESS is also added with this release (B2ACCESS is still in development, and more Identity Providers will be added in B2ACCESS in the near future). The release also includes some bug fixes.

Detailed Changelog
------------------
[#617] (../issues/617) Resource type selection not functional for Linguistics deposits (bugfix)

[#579] (../issues/579) Domains hang at deposit step, when restricted access (bugfix)  

[#573] (../issues/573) Add defaults to UI select controls  

[#556] (../issues/556) OAI identifiers are not custom/unique

[#555] (../issues/555) Improve oai_dc content

[#544] (../issues/544) RestAPI body (JSON) structure

[#523] (../issues/523) Files with non-ascii letters in file name can not be downloaded (bugfix)

[#474] (../issues/474) AAI: Unity authentication for B2SHARE

[#437] (../issues/437) account activation is not working (bugfix)

[#428] (../issues/428) Help: web admin guides (bugfix)


# B2HARE version 1.3
Released 2015-03-02

Overview
--------
Release 1.3 includes metadata improvements, documentation updates, REST API documentation and a new community domain, RDA. It also includes some bug fixes.

Detailed Changelog
------------------
[#566] (../issues/566) Check against duplication of domain field names when invenio starts 

[#563] (../issues/563) RestAPI record incorrect url prefix in JSON

[#559] (../issues/559) RestAPI authentication bugs

[#543] (../issues/543) Multi file upload not working

[#542] (../issues/542) RestAPI: URL for restricted files should be hidden

[#541] (../issues/541) "Discipline" field in the generic schema 

[#540] (../issues/540) Add new community/domain extension: RDA

[#536] (../issues/536) ListMetadataFormats: metadata prefixes point to wrong schema

[#535] (../issues/535) Update user guide for B2SHARE 

[#534] (../issues/534) License wizard documentation 

[#484] (../issues/484) record: Show dataset license more conspicuous 

[#482] (../issues/482) Update user guide screenshots 

[#367] (../issues/367) REST API User's Guide

[#273] (../issues/273) Resource Type duplicated Bug



# B2HARE version 1.2
Released 2015-02-02

Overview
--------
Release 1.2 includes improvements of the REST API and a new community domain, GBIF

Detailed Changelog
------------------
[#521] (../issues/521) REST API: Domain specific metadata response fields

[#499] (../issues/499) REST API: create deposits in multiple requests

[#491] (../issues/491) Add new community/domain extension: GBIF

[#431] (../issues/431)	REST API: upload via http multipart

[#415] (../issues/415) Firefox search bar text-input width too small

# B2HARE version 1.1.1
Released 2014-12-19

Overview
--------
Release 1.1.1 is a bug fix release.

Detailed Changelog
------------------
[#512] (../issues/512) Progressbar won't update when uploading files / link to uploaded files won't work

[#519] (../issues/519) REST API response field 'authors' is null when more than one creator

[#522] (../issues/522) REST API: files with non-ascii letters in file name returns "Internal server error" on API requests



# B2HARE version 1.1 
Released 2014-12-17

Overview
--------
B2SHARE version 1.1 brings a new License Wizard - a helpful tool for choosing the correct license when uploading data to B2SHARE - and a REST API for integration and retrieval of data and metadata.

Detailed Changelog
------------------
[#145] (../issues/145) Licenses chooser for open data

[#483] (../issues/483) deposit: License tooltip is incorrect (bugfix)

[#513] (../issues/513) RestAPI: Edit return values



# B2HARE version 1.0.2
Released 2014-11-03

Overview
--------
Release 1.0.2 is a bug fix release.

Detailed Changelog
------------------
[#110] (../issues/110) Controlled vocabulary of Language Code

[#450] (../issues/450) Typeahead seems broken in all environments

# B2HARE version 1.0.1
Released 2014-10-20

Overview
--------
Release 1.0.1 is a bug fix release.

Detailed Changelog
------------------

[#362] (../issues/362) Main search bar input-field full width, text above

[#363] (../issues/363) Add breadcrumbs to every page

[#387] (../issues/387) Multi configuration (deployment, development)

[#407] (../issues/407) Record information tab doesn't work after clicking others

[#430] (../issues/430) Remove BETA tag

[#432] (../issues/432) Unify install_b2share and install_b2share_dev scripts with a required parameter

# B2HARE version 1.0 
Released 2014-09-22

Overview
--------
B2SHARE version 1.0 is the first stable release of B2SHARE. To achive this, a large amount of bugs have been fixed and the user interface has been improved to enhance the user experience. B2SHARE version 1.0 has been deployed in the EUDAT B2SHARE service.

Detailed Changelog
------------------

[#44] (../issues/44) Improve OAI_DC formats (add more fields)

[#81] (../issues/81) Documentation: more extensive explanation of open vs restricted access

[#225] (../issues/225) Some records are not displayed correctly in search results

[#322] (../issues/322) Unify the documentation regarding installation of b2share-next

[#343] (../issues/343) Test abuse form for b2share-next

[#357] (../issues/357) Search filtering on: 'Any author' timeout

[#361] (../issues/361) Add tags link on record page not implemented (or buggy)

[#366] (../issues/366) Depositing a file with non-ascii name fails

[#368] (../issues/368) Metadata buttons for data deposit in Chrome do not work

[#369] (../issues/369) HTTP redirects to wrong host after login

[#370] (../issues/370) Change access via 'Open access' button in Safari does not work

[#373] (../issues/373) High CPU load generated by bibsched

[#375] (../issues/375) Record processing screen missing `b2share-style.css`

[#379] (../issues/379) Register-account does not work on testing

[#380] (../issues/380) Update User Guide with new features for version 1.0

[#383] (../issues/383) Change site name (CFG_SITE_NAME) to 'B2Share' (case dependent) in the install script

[#384] (../issues/384) The view of a record needs more metadata info

[#392] (../issues/392) User account logout after HTTP to HTTPS context switch

[#393] (../issues/393) Missing link to "request data" on `open access = no`

[#394] (../issues/394) Missing favicon on new Invenio environments

[#395] (../issues/395) Viewing of `open access = no` data template is not styled

[#396] (../issues/396) Upload of `open access = no` on testing fails

[#397] (../issues/397) Uploading issue on testing

[#399] (../issues/399) Searching with an empty string returns Internal Server Error

[#402] (../issues/402) Page not found: 'request data' of `open access = no`

[#406] (../issues/406) Search bar blue colour missing


# B2SHARE BETA version 0.7
Released 2014-08-18

Overview
--------
B2SHARE 0.7 finalises the transition to the latest version of Invenio. An enhancement in this relase is that authentication for the REST API is now supported. We also have a new module for documentation, so documentation does not need to be copied from the wiki anymore, and automatic testing has been improved. The release also includes bug fixes.

Version 0.7 is only released as source code. It is not deployed in the EUDAT B2SHARE service.

Detailed Changelog
------------------

### Adaptions to match the latest version of Invenio
[#285] (../issues/285) Integrate the invenio/PU branch

[#323] (../issues/323) Switch repos and installation scripts to the new version

[#335] (../issues/335) Port the remaining files to b2share-next

[#347] (../issues/347) Error building b2share-next branch

[#350] (../issues/350) Replace the master branch with b2share-next, make sure the scripts still work

### Enhancements
[#286] (../issues/286) Run the existing invenio tests

[#326] (../issues/326) Create a module for b2share docs

[#312] (../issues/312) REST API: investigate oauth support in Invenio

[#313] (../issues/313) REST API: Implement or port OAuth support

[#344] (../issues/344) REST-API optional auth access to public

### Bug fixes
[#317] (../issues/317) 404 after clicking 'deposite another item'

[#333] (../issues/333) Replace 'simplestore' references in source code, comments and elsewhere


# B2SHARE BETA version 0.6
Released 2014-07-25

Overview
--------
B2SHARE 0.6 has been rewritten to support the latest version of Invenio. An enhancement in this release is the enabling of comments for deposited material. The release also includes some bug fixes.

Version 0.6 is only released as source code. It is not deployed in the EUDAT B2SHARE service.

Detailed Changelog
------------------

### Adaptions to match the latest version of Invenio
[#298] (../issues/298) Add wiki description of the github structure for transitioning to the PU branch

[#307] (../issues/307) Port simplestore depositing module to b2share-next

[#308] (../issues/308) Move the `invenio-scripts/invenio-pu` installation scripts to a new branch

### Enhancements

[#148] (../issues/148) Turn on Comments

### Bug fixes
[#126] (../issues/126) Optimize our use and settings of Invenio

[#203] (../issues/203) Download file button should save files always

[#275] (../issues/275) Errors in adding a comment to a record

[#278] (../issues/278) User password changing

[#280] (../issues/280) Facet widget goes on top of searchbox

[#301] (../issues/301) bibscheduler dies while starting



# B2SHARE BETA version 0.5.1
Released 2014-05-22

Overview
--------
The BETA version 0.5.1 is a strict bug fix release.

Detailed Changelog
------------------
[#214](../issues/214) "Output format" in SEARCH SETTINGS doesn't do anything

[#272](../issues/272) Comment text field too large

[#282](../issues/282) Comment link is missing record path

[#287](../issues/287) "Request data for closed Data" form has no recaptcha box

[#290](../issues/290) Access to user account failed


# B2SHARE BETA version 0.5
Released 2014-04-22

Overview
--------
- Major improvements have been made to:
  - metadata creation interface, 
  - depositing, and 
  - search/browse functionality,
- a new community extension has been added (BBMRI), and
- various bugs have been fixed.

Detailed Changelog
---------

### Metadata form and depositing:

[#98](../issues/98) adding tags afterwards (improvement)

[#109](../issues/109) Immediate ingest (improvement)

[#154](../issues/154) Tooltips should use Bootstrap instead of JQuery (improvement)

[#161](../issues/161) Fix "Creator" and "Contributor" attributes (improvement)

[#167](../issues/167) Improve metadata form (tooltips texts, placeholders, input fields, automatically generated values for publisher, publication date and language) (improvement)

[#194](../issues/194) Contact info attributes (improvement)

[#204](../issues/204) The list controls in deposits should allow for multiple values (improvement)


### Search and browse:

[#43](../issues/43) Inconsistent placement of search bar in the blue bar (new design) (improvement)

[#91](../issues/91) Truncate "latest deposits" text of each record, only show the first line(s) (improvement)

[#93](../issues/93) Modify installation script to make domains to websearch configuration also (improvement)

[#113](../issues/113) Make toggle character of collections obvious (improvement)

[#213](../issues/213) Search results - download doesn't work (improvement)

[#225](../issues/225) Some records are not displayed correctly in search results (missing title, description) (bugfix)


### Community extensions:

[#96](../issues/96) Improve the list of ontology languages for EUON (controlled vocabulary) (improvement)

[#150](../issues/150) Community extension for BBMRI (new feature)

[#205](../issues/205) The list fields (when depositing) should only allow predefined values from the lists (improvement)

[#207](../issues/207) Change icon for Biomedical Research domain (improvement)


### Record page:

[#206](../issues/206) The record page doesn't need to show the checksum so prominently (improvement)

[#209](../issues/209) Displaying records in the same collection (from record page) doesn't work (bugfix)

[#224](../issues/224) Record page says new record, although the record is non-existing (bugfix)

[#231](../issues/231) The record page should return "Error" when the URL is incorrect (bugfix)

[#235](../issues/235) The "new record" page should look better and be dynamic (improvement)


### Documentation:

[#54](../issues/54) The ToU, FAQ, About markup documents should be copyed from the wiki during build (improvement)

[#215](../issues/215) Make wiki page for adding community extensions (new feature)


### Restricted data:

[#101](../issues/101) closed data not clearly indicated in GUI. (improvement)

[#187](../issues/187) "Request data" for closed resources (new feature)


### PIDs:

[#155](../issues/155) B2SHARE Handle prefix (improvement)


### General configuration:

[#139](../issues/139) CFG_SITE_NAME variable defined as "SimpleStore" in configuration (changed to 'B2SHARE') (bugfix)

[#236](../issues/236) Move invenio-local.conf data to invenio.conf, keep only passwords in invenio-local.conf (improvement)


### Metadata harvesting:

[#40](../issues/40) Change /oai2d to answer through normal http, not https (bugfix)

[#116](../issues/116) Improve sets provided through OAI-PMH (improvement)


### Abuse form:

[#246](../issues/246) Update abuse_form.html (bugfix)

[#260](../issues/260) Abuse form returns "Internal Server Error" on submit (bugfix)

[#265](../issues/265) Add field for captcha public key (bugfix)


### Previewing:

[#238](../issues/238) PDF Previewing won't work due to incorrect URL generated (bugfix)


### User accounts:

[#73](../issues/73) accounts seem to be usable even with account policy requiring account activation (bugfix)
