Document state: DRAFT

Document version: 0.2

Updated: 2014-12-17

Author: Carl Johan Håkansson (cjhak@kth.se)

[](#)[](#)

IMPORTANT NOTE: this document describes the B2SHARE REST API at a point
in time when the API is still in a development state. This document is
currently also under development. What is said below might change. The
API is planned to be production ready in December 2014. However, the API
will also continue to be further developed after December 2014.

The B2SHARE HTTP REST API
=========================

The B2HARE HTTP REST API can be used for interacting with B2SHARE via
external programs, for example for integrating with other web-sites,
like e.g. research community portals, or for up- or downloading of large
data sets that are not easily handled via a web browser. The REST API
can also be used for metadata harvesting.

Using the API
-------------

The REST API is used by letting a program make requests by calling a URL
via the standard HTTP protocol’s GET or POST methods.

Authentication
--------------

Only authenticated users can use the API. Authentication is made by
passing an access token in the request. The access token is an encrypted
string which can be created in the user profile when logged in to the
B2SHARE web user interface. B2SHARE’s access tokens follow the OAuth 2.0
standard.

To get an access token, login to B2SHARE and click your username, then
choose “Account” and then click “Applications” in the menu to the left.

![Screenshot from 2014-11-18 12:54:11.png](img/rest-api/image00.png)

Click on “New token”, enter a name and click “Create”:

![Screenshot from 2014-11-18 12:55:03.png](img/rest-api/image02.png)

This will create an access token, your access token is visible under
“Access token” on the screen:

![Screenshot from 2014-11-18 13:16:07.png](img/rest-api/image01.png)

Please note that this is the only time the access token is visible, so
copy it to a safe place. Then click “Save”. The access token is now
ready for use. Access tokens can be deleted with the delete button for
the particular token, which is found by clicking the token’s name in the
menu “Applications”.

Making Requests
---------------

Requests are made by calling an URL with parameters as described below.
Each URL consists of a base url and a path. One of the following base
urls can be used for the current B2SHARE instance:

[https://b2share.eudat.eu](https://www.google.com/url?q=https%3A%2F%2Fb2share.eudat.eu&sa=D&sntz=1&usg=AFQjCNGUtofAql6OeOosSL21GrwxjxJsmQ)
- the base url for the production site.

[https://trng-b2share.eudat.eu](https://www.google.com/url?q=https%3A%2F%2Ftrng-b2share.eudat.eu&sa=D&sntz=1&usg=AFQjCNHWfDuXYe9lmS0o0ABNE5CJlIHwWA)
- the base url for the training site. Use this base URL for testing.

[](#)[](#)

Note: during development are new versions of the API only available on
the development server: https://test-eudatis.csc.fi

Each allowed request is described below as follows:

Description - A description of the function of the request.

URL path - grammar for the allowed paths used together with one of the
base URLs above.

HTTP method - whether the HTTP protocols GET or POST method is used.

Example - an example of usage using the program curl from the command
line. “example.org” is used as a fictive base URL for the examples.
Substitute “example.org” with a base URL from the list above.

Variables in the descriptions:

ACCESS\_TOKEN - represents an access token created as described above
(mandatory)

COMMUNITY\_NAME - name of a user community in B2SHARE (optional)

PAGE\_SIZE - size of page for pagination of output data (optional)

PAGE\_OFFSET - page offset (page number) for paginated output data
(optional)

RECORD\_ID - identifier for a specific deposition

### List depositions per community

Description: List all depositions for a specific community (and
accessible for the authenticated user).

URL suffixes:

/api/depositions/COMMUNITY\_NAME?access\_token=ACCESS\_TOKEN

/api/depositions/COMMUNITY\_NAME/PAGE\_SIZE?access\_token=ACCESS\_TOKEN

/api/depositions/COMMUNITY\_NAME/PAGE\_SIZE/PAGE\_OFFSET?access\_token=ACCESS\_TOKEN

HTTP method: GET

Example: curl -i
http://example.org/api/depositions/BBMRI/2/3?access\_token=LKR35GP7TF

### List all accessible depositions

Description: List all depositions (which are accessible for the
authenticated user)

URL suffixes:

/api/depositions?access\_token=ACCESS\_TOKEN

/api/depositions/PAGE\_SIZE?access\_token=ACCESS\_TOKEN

/api/depositions/PAGE\_SIZE/PAGE\_OFFSET?access\_token=ACCESS\_TOKEN

Http Method: GET

Example: curl -i
http://example.org/api/depositions?access\_token=LKR35GP7TF

### List information about a deposit

Description: Retrieve information about requested record

URL suffix: /api/deposit/RECORD\_ID?access\_token=ACCESS\_TOKEN

Http Method: GET

Example: curl -i
http://example.org/api/deposit/57?access\_token=LKR35GP7TF

### Create depositions

Description: Deposit (a collection of) deposition(s) (for a specific
community) for the currently authenticated user

URL suffix: under development

Http Method: POST

Example: TBD

### Responses

All response bodies are JSON encoded (UTF-8 encoded).

A deposition is represented as a JSON object: { "field1": value, … }\
A collection of depositions is represented as a JSON array of objects: [
{ "field1": value, ... }, … ]\
Timestamps are in UTC and formatted according to ISO 8601:
YYYY-MM-DDTHH:MM:SS+00:00

### Response Fields

[](#)[](#)

Field name

JSON data type

Description

recordID

Number

The depositions’s unique ID number

authors

String

Creator’s full name (comma separated if more than one)

title

String

Name of the deposition

description

String

Description of the deposition

domain

String

Scientific domain

date

String

Deposit date

pid

String

The persistent identifier for the deposition

email

String

Depositor’s e-mail

file\_url

String

URL(s) to the deposited file(s)

licence

String

License type for the deposit

files

Object Array

Deposited file’s/files’:

-   full\_name: file name with extension (String)
-   url: relative url path to file (String)
-   size: size of the file (Number)



