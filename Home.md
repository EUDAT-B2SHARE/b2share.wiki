Welcome to the B2SHARE Development wiki!

[User documentation](wiki/User-Documentation) has been copied from Confluence. In order to add/edit attachments and/or images to wiki, you need to clone it: `git clone https://github.com/SimpleStore/simplestore.wiki.git`.

The team
---------
If you are not here and you should be, add yourself!

|dev's name            | Github login | From  | Responsibility |
|----------------------|--------------|-------|----------------|
| Pavel Straňák        | @stranak     | CUNI  | lead           |
| Klára Pešková        | @peskk3am    | CUNI  | dev            |
| Pietari Hyvärinen    | @Kallio      | CSC   | deployment lead|
| Lassi Lehtinen       | @llehtine    | CSC   | deployment / dev |
| Ilja Livenson        | @livenson    | KTH   | dev (emergency help only) |
| Huw Morris           | @huwmorris   | STFC  | dev            |
| Carl Johan Håkansson | @cjhak       | KTH   | documentation / dev |
| Emanuel Dima         | @emanueldima | EKUT  | dev            |
| Urpo Kaila           | @ukaila      | CSC   | security       |
| ~~Adrian Mouat~~     | @amouat      |~~KTH~~| original architect & dev (retired) |
| Hilary Hanahoe       | @hhanahoe    | TRUST | communications |
| Mikael Karlsson      | @noumar      | CSC   | OAI-PMH, metadata |
| Sarah Berenji Ardestani | @sarahba  | KTH   | dev |
| Martin Philipp Hellmich | @mhellmic | CERN  | B2SHARE (and Invenio) / B2SAFE interaction |



Project Cleanup
----------------
- We have 7 [branches not merged in](branches) and **5 of them** old, dormant with no pull requests. 
    + If they are obsolete, delete them (their respective authors).
    + If they are not obsolete, finish them and create pull requests.
    + Either way, resolve the original JIRA issues.
- We still have a lot of open Issues in the [EUDAT JIRA][jira]. Can we really move to the Github tracker?
    + I find using the CSC JIRA horrible:
        - I need to login every second click
        - 30% of time links don't work for me. E.g. claiming: "the value 'EUDAT' does not exist for the field 'project'."
        - In one view I see [25 Issues for component=SimpleStore](https://jira.csc.fi/sr/jira.issueviews:searchrequest-printable/temp/SearchRequest.html?jqlQuery=project+%3D+EUDAT+AND+issuetype+%3D+Task+AND+component+%3D+SimpleStore+AND+status+in+%28Open%2C+%22In+Progress%22%2C+Reopened%29+ORDER+BY+due+ASC%2C+labels+ASC%2C+assignee+ASC&tempMax=1000). If I go to the same JIRA from a different place [it looks different and gives me 34 unrecolved Issues][jira].
    + At the same time Github tracker has problems too. It is very primitive:
        - No priorities. We could use tags, but they can not be used to sort for instance.
        - No attachments. Other than gif, jpg, or png, you can't include any file. A logfile? No way.
        - No componets. Not sure we need them, but it might be useful: GUI, OAI-PMH, Invenio, OAI-PMH?
        - Everybody is by default subscribed to notifications on every Issue. A lot of garbage for each of us. I can't assign specific team members as "watchers" of an Issue.
        - Only nicknames, no mapping to real names. (Maybe just my problem, though.)
    + I find Bitbucket to be the best of both worlds, but I am reluctant to move everything there. 
    + Any votes?

[branches]: https://github.com/SimpleStore/simplestore/branches
[jira]:     https://jira.csc.fi/issues/?jql=project%20%3D%20EUDAT%20AND%20resolution%20%3D%20Unresolved%20AND%20component%20%3D%20SimpleStore%20ORDER%20BY%20priority%20DESC