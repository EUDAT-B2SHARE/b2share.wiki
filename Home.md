Welcome to the B2SHARE Development wiki!

[User documentation](wiki/User-Documentation) has been copied from Confluence. In order to add/edit attachments and/or images to wiki, you need to clone it: `git clone https://github.com/EUDAT-B2SHARE/b2share.wiki.git`.


B2SHARE Instances
------------------
We run three publicly available B2SHARE instances managed by the CSC deployment team (@Kallio and @llehtine):

- **[b2share.eudat.eu](http://b2share.eudat.eu)**
    - this is the real thing: The repository for general public. It is in full production, assigns real PIDs, only real records for real scientific data and publications should be submitted. **not for testing with fake records**. Running the latest stable revision (i.e. the latest closed Milestone).
- **[trng-b2share.eudat.eu](http://trng-b2share.eudat.eu)**
    - this is our training repository: Running the same code as the production repository (i.e. a stable revision), but intended just for user training and evaluation. **The database is not preserved long term. Don't submit real data here.**
- **[https://test-eudatis.csc.fi](https://test-eudatis.csc.fi)**
    - this is our developers' testing repository: We deploy new features here, complete and test releases before deployment. Running the latest HEAD from our Master branch.

Developers' corner
------------------

- [How to add a community extension](https://github.com/B2SHARE/b2share/wiki/How-to-add-new-communities)

- [Useful tools for debugging](https://github.com/B2SHARE/b2share/wiki/Debugging-tools)

- [[Collaborating]]

The team
---------
If you are not here and you should be, add yourself!

|dev's name            | Github login | From  | Responsibility |
|----------------------|--------------|-------|----------------|
| Carl Johan Håkansson | @cjhak       | KTH   | product manager / documentation / dev |
| Emanuel Dima         | @emanueldima | EKUT  | lead developer |
| ~~Klára Pešková~~        | ~~@peskk3am~~    | ~~CUNI~~  | dev (retired) |
| Pietari Hyvärinen    | @Kallio      | CSC   | deployment lead|
| Lassi Lehtinen       | @llehtine    | CSC   | deployment / dev |
| Huw Morris           | @huwmorris   | STFC  | dev            |
| Urpo Kaila           | @ukaila      | CSC   | security       |
| Hilary Hanahoe       | @hhanahoe    | TRUST | communications |
| Mikael Karlsson      | @noumar      | CSC   | OAI-PMH, metadata |
| Sarah Berenji Ardestani | @sarahba  | KTH   | dev |
| Martin Philipp Hellmich | @mhellmic | CERN  | B2SHARE (and Invenio) / B2SAFE interaction |
| Dennis Blommensteijn | @dblommesteijn | SURFsara | dev |
| ~~Adrian Mouat~~     | ~~@amouat~~      |~~KTH~~| original architect & dev (retired) |
| ~~Ilja Livenson~~        | ~~@livenson~~    | ~~KTH~~   | dev (retired) |
| ~~Pavel Straňák~~        | ~~@stranak~~     | ~~CUNI~~  | product manager (retired) |