Welcome to the B2SHARE Development wiki!

B2SHARE Instances
------------------
We run three publicly available B2SHARE instances managed by the CSC deployment team (@Kallio and @llehtine):

- **[b2share.eudat.eu](http://b2share.eudat.eu)**
    - this is the real thing: The repository for general public. It is in full production, assigns real PIDs, only real records for real scientific data and publications should be submitted. **not for testing with fake records**. Running the latest stable revision (i.e. the latest closed Milestone).
- **[trng-b2share.eudat.eu](http://trng-b2share.eudat.eu)**
    - this is our training repository: Running the same code as the production repository (i.e. a stable revision), but intended just for user training and evaluation. **The database is not preserved long term. Don't submit real data here.**
- **[https://test-eudatis.csc.fi](https://test-eudatis.csc.fi)**
    - this is our developers' testing repository: We deploy new features here, complete and test releases before deployment. Running the latest HEAD from our Master branch.

Maintained versions:
--------------------
These are the versions of B2SHARE with the corresponding level of maintenance:

| Version | Maintained |
|---------|:----------:|
|   1.x   |    NO      |
|   2.0.x |    YES     |

A non maintained version will not have any new version released. Thus not bug or security issue will be fixed.

Developers' corner
------------------

- [How to add a community extension](https://github.com/B2SHARE/b2share/wiki/How-to-add-new-communities)

- [Useful tools for debugging](https://github.com/B2SHARE/b2share/wiki/Debugging-tools)

- [[Contributing]]

- [[Running alternative versions/branches in a Docker container]]

The team
---------
see https://github.com/EUDAT-B2SHARE/b2share/blob/evolution/AUTHORS.rst
