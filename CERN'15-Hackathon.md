**8-9 July 2015**

# Location & Room

CERN, Geneva

Room 600-R-002 (Building 600) on the 8th of July.

Room 513-R-068 (Building 513) on the 9th of July morning.

Room 600-R-001 (Building 600) on the 9th of July afternoon.

# Agenda

Wednesday 8 July 12:00 - 18:00: Discussion of the new architecture for B2SHARE 2.0

Thursday 9 July 9:00 - 16:30: Start developing B2SHARE 2.0

# Topics

* B2SHARE 2.0
    - layered architecture
    - backend API sketch
    - UI remake (tech, design)
    - domain metadata schema

* Rediscuss the git development workflow, write down the correct workflow and make sure we all understand and respect it
 
# Participants

- Nicolas
- Carl Johan
- Sarah
- Lassi
- Dennis
- Emanuel


# Decisions taken for B2Share 2.0

## We will switch to Invenio 3.0
### Why:
1. *Now is the right time to do it*. Invenio3 will be a big refactoring of Invenio 2. It will be a lot cleaner, without the legacy modules and with clearly defined APIs. As we refactor a lot of things for B2Share 2.0 it's better to switch to it now.
2. *It will have a new Json Schema*. We will need this new schema which is much better than MARC schema.

### How:
We will switch to master branch of Invenio for this summer, separating at the same time Invenio and B2Share. Invenio 3 should be released by the end of august.

### Notes:
- We noted that we want to be able to modify the json schema easily in the database. Not only on files. The Json schemas need to be on files too because of the way it works (inter-file references). Maybe we can generate the files from the database. FUTURE WORK.

## Docker and Pypi for release and deloyment of B2Share 2.0

1. We will use Docker for release and production.
2. *Nicolas* will also release on Pypi for bare-metal deployment.

### Why:
Because it simplify things a lot.

## We will use the AngularJS UI for the front end
### Why:
1. AngularJS has proven to be a good framework. We already have a prototype which works quite well.
2. It will enable us to make a great REST API.

### How:
The AngularJS UI will use the REST API which we will implement in our overlay of Invenio.

## We will use Invenio Submit module instead of our own
### Why:
1. Invenio Submit module has a lot of features we want for B2Share version 2.0 or later. Examples: the generation of thumbnails for pictures, the generation of multiple resolutions of submitted video files, curation/validation workflows...
2. We don't have enough workforce to do all these features ourselves. We would have to choose which one we want to implement.

### How:
1. The current B2Deposit module contains a lot of things which could be in different modules. The first step is to split b2deposit.
2. Then we remove b2deposit and refactor what need to be refactor in order to use Invenio deposit module.


## We will have multiple repositories on Github and use Invenio as a dependency.
### Why:
We have right now Invenio source code copied in B2Share. This has proven to be impractical for integrating new versions of Invenio.

### How:
We will use 

TODO



