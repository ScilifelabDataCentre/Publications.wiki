Here are explanations of some terms used in the Publications system.

### Acquire

A curator may acquire a publication. The publication is then blocked for a limited period of time (1 day by default) from editing by any other curator.

Note that it is not necessary to acquire a publication in order to edit it. This is just a mechanism to announce to other curators that one is going to work on the publication entry and prohibits interference from any other curator.

Only the admin and the curator can release the publication during the period. The publication remains acquired after the acquisition period has expired, but any curator will then be able to release it.

### Admin

An admin (also called site administrator) is an account in the system with all available privileges, including creating, enabling and disabling curator accounts. Only the admin can edit labels and assign them to curators. The admin can add, edit, delete and blacklist publication references.

Contact information for you admin is located in the [Contacts page](https://publications.scilifelab.se/contact).

### Blacklist

The blacklist is a list of PubMed identifiers and DOI's of publication references that should not be present in the database. The idea is that a curator should be able to decide that a specific publication reference is clearly irrelevant for the database, delete the entry from the database, and simultaneously ensure that it does not get added at a later stage.

Automatic import procedures must not add publication references that are present in the blacklist.

A curator may override a blacklist entry by explicitly checking an input box in the fetch page. This is to allow rescinding a previous decision, and should be used with care.

### Curator

A curator is an account in the system with the privileges to add, edit, delete and blacklist publication references, and to add the labels which it has been assigned by the admin. A curator account requires login. It is created by the admin, it is not possible to register one's own account.

Curator accounts are usually held by the head of facility (HF) or HF delegates who have the responsibility of keeping track of the publications for their facility.

### Delete

A publication reference may be deleted, in which case all its information is removed from the database, as expected. There is nothing to stop this publication reference from being added again. This is different from blacklisting (see above) a publication reference, which deletes it **and** precludes it from being fetched again.

### Label

A label is a classification of a publication reference. It is used to denote which facilities were involved in a publication, but can also be used for other classification purposes. Only the admin can define new labels, and set which curators can assign which labels. See also [qualifier](#qualifier).

### Override

If a publication has been wrongly blacklisted, or the database policy has changed, then a previously blacklisted publication reference may be fetched if the curator checks the override input box in the fetch page.

### Qualifier

A label may be qualified, if the the site has been so configured. This is used to denote the type of association between the publication and the label. In the [SciLifeLab Publications system](https://publications.scilifelab.se/), the qualifiers are:

- Service: Publication where facility members are not in the authors list.
- Collaborative: Publication where a facility member is in the authors list.
- Technology development: Publication with facility internal technology development. A facility member is in the authors list.

### QC

Quality control flags can be set for different aspects of a publication by any curator. The flag can be either `True`, meaning the aspect is OK, or `False`, meaning something is wrong with the publication data which needs to be fixed. The date and the curator is recorded when the flag is set.

### Release

A publication that has been acquired by a curator must eventually be released, which means that it can be acquired and/or edited by any other curator. During the acquisition period (by default 1 day) only the admin and the acquiring curator can release it. After that period, any curator may release it.

### Xref

An xref is a reference to an external resource, most often a database entry. Ideally, it should be accessible on the web. The reference consists of two parts: The database (`db` in the source code) and the accession (`key`). In those cases where the database provides a URL template, the system can be configured to allow the button in the interface to open a new browser tab for the database entry.

There is currently also an optional free-text description field associated with an xref. This may be used for a brief characterization of the data available in the database entry.

The procedure to add xrefs to a publication is described in [Add dataset xrefs](../wiki/Add-dataset-xrefs).

### Xref-curator

An xref curator is an account in the system with the privilege to edit the xrefs of publications. The use case is when a user wants to add many xrefs to several publications, but should not be allowed to edit the publications as such.
