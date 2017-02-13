These are the workflows the B2SHARE team currently follows.

Release B2Share:
----------------

1. run all the tests and test manually

2. go through the list of commits and create a coherent change log, put it in the CHANGELOG file and the release notes

3. increase version number

4. create a tag

5. ask devop to update the server

6.1. if it works create the release

6.2. if it does not work, remove the tag, fix and back to [1]

**Note**: CSC server update might not be part of the release procedure in the future.
