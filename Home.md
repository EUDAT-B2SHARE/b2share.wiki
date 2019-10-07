Welcome to the B2SHARE Development wiki!

General information
-------------------
For more general information about B2SHARE, please see the [EUDAT website](https://eudat.eu):
- [B2SHARE general information](https://eudat.eu/services/userdoc/b2share)
- [B2SHARE FAQ](https://eudat.eu/services/userdoc/b2share-faq)
- [B2SHARE Usage](https://eudat.eu/services/userdoc/b2share-usage)
- [B2SHARE Deployment](https://eudat.eu/services/userdoc/b2share-deployment)
- [B2SHARE REST API](https://eudat.eu/services/userdoc/b2share-http-rest-api)

B2SHARE Instances
------------------
We run three publicly available B2SHARE instances managed by the CSC deployment team (@Kallio and @llehtine):

- Production: **[b2share.eudat.eu](http://b2share.eudat.eu)**
    - This is the real thing: The repository for general public. It is in full production, assigns real PIDs, only real records for real scientific data and publications should be submitted. **not for testing with fake records**. Running the latest stable revision (i.e. the latest closed Milestone).
    - See the [FAQ](https://eudat.eu/services/userdoc/b2share-faq) for more information.
- Training: **[trng-b2share.eudat.eu](http://trng-b2share.eudat.eu)**
    - This is our training repository: Running the same code as the production repository (i.e. a stable revision), but intended just for user training and evaluation. **The database is not preserved long term. Don't submit real data here. Any ingested data will become public.**
    - See the [FAQ](https://eudat.eu/services/userdoc/b2share-faq) for more information.
- Test: **[https://eudat-b2share-test.csc.fi](https://eudat-b2share-test.csc.fi)**
    - This is our developers' testing repository: We deploy new features here, complete and test releases before deployment. Running the latest HEAD from our Master branch.

Maintained versions:
--------------------
These are the versions of B2SHARE with the corresponding level of maintenance:

| Version | Maintained |
|---------|:----------:|
|   1.x   |    NO      |
|   2.1.x |    YES     |

A non maintained version will not have any new version released. Thus not bug or security issue will be fixed.

Developers' corner
------------------

- [Useful tools for debugging](https://github.com/B2SHARE/b2share/wiki/Debugging-tools)

- [[Contributing]]

- [[Running alternative versions/branches in a Docker container]]

The team
---------
see https://github.com/EUDAT-B2SHARE/b2share/blob/evolution/AUTHORS.rst
