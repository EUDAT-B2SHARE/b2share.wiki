# B2SHARE v2 Test Plan

This is the master test plan for B2SHARE version 2. The test cases specified below must inspect all the aspects of the software, including: user login and user related features, record lifecycle, access permissions, community visualisation and management, etc.  We assume a manual, black box, testing method: the tester will be using a browser and connect to the B2SHARE v2 testing server.

## Test Cases

### 100. User login with B2ACCESS
### 200. Anonymous user cannot create a new record
### 300. Create a new record draft
### 400. Publish a record
### 500. Search for a specific record
### 600. HTTP API


## TODO
- access token
  - records lifecycle: creation, editing and publishing of records
        - fast record search
        - PID for each public record
        - automated record versioning
        - simple authorisation system: the record owners can edit/publish records; the published records' metadata is publicly available; record files are readable only if the record is published and marked as open access.
        - support for custom metadata templates for each community
    - HTTP API for creating, editing and publishing records
        - basic documentation included
    - OAI-PMH support with DC and MarcXML metadata formats

    - integration of B2DROP: easily put files from B2DROP into a draft record
    - individual file checksums

Notably missing features compared to v1 (coming in the next RCs):
    - comments and reviews for datasets
    - 'report abuse' and 'request access to private record' functions
    - embargo date is currently ignored

Work in progress features (to be released in the following RCs):
    - embargo support
    - DOIs for published records
    - PIDs for files
    - user interface and HTTP APIs for managing user communities and their metadata (in progress but not yet ready)
    - file download statistics 
    - community administrators and community member roles for finer grained access control
    - UI and HTTP API for navigating record versions
