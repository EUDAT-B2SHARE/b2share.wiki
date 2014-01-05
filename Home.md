Welcome to the B2SHARE Development wiki!

[User documentation](User-Documentation.md) has been copied from Confluence. In order to add/edit attachments and/or images to wiki, you need to clone it: `git clone https://github.com/SimpleStore/simplestore.wiki.git`.

The team
---------
If you are not here and you should be, add yourself!

|dev's name            | Github login | From  | Responsibility |
|----------------------|--------------|-------|----------------|
| Pavel Straňák        | @stranak     | CUNI  | lead           |
| Klára Pešková        | @peskk3am    | CUNI  | dev            |
| Pietari Hyvärinen    | @Kallio      | CSC   | deployment lead|
| Lassi Lehtinen       | @llehtine    | CSC   | deployment / dev |
| Ilja Livenson        | @livenson    | KTH   | dev            |
| Huw Morris           | @huwmorris   | STFC  | dev            |
| Carl Johan Håkansson | @cjhak       | KTH   | documentation / dev |
| Emanuel Dima         | @emanueldima | EKUT  | dev            |
| Urpo Kaila           | @ukaila      | CSC   | security       |
| Adrian Mouat         | @amouat      |~~KTH~~| original architect & dev (retired) |


Project Cleanup
----------------
- We have 7 [branches not merged in](branches) and **5 of them** old, dormant with no pull requests. 
    + If they are obsolete, delete them (their respective authors).
    + If they are not obsolete, finish them and create pull requests.
    + Either way, resolve the original JIRA issues.
- We still have a lot of open Issues in the [EUDAT JIRA][jira]
    + can we really move to the primitive Github tracker?

[branches]: https://github.com/SimpleStore/simplestore/branches
[jira]:     https://jira.csc.fi/issues/?jql=project%20%3D%20EUDAT%20AND%20resolution%20%3D%20Unresolved%20AND%20component%20%3D%20SimpleStore%20ORDER%20BY%20priority%20DESC