Here are explanations of some terms used in the Publications system.

### Acquire

A curator may acquire a publication. The publication is then blocked for a limited period of time (1 day by default) from editing by any other curator.

Note that it is not necessary to acquire a publication in order to edit it. This is just a mechanism to make clear to other curators that one is going to work on the publication entry and does not want interference from any other curator.

Only the admin and the curator can release the publication during the period. The publication remains acquired after the acquisition period has expired, but any curator will be able to release it.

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

### Release

A publication that has been acquired by a curator must eventually be released, which means that it can be acquired and/or edited by any other curator. During the acquisition period (by default 1 day) only the admin and the acquiring curator can release it. After that period, any curator may release it.

### Verified

A publication reference may be in one of two different states: **verified** and **unverified**.

When a publication reference is fetched, it is automatically set as **unverified**. The idea is that a curator must check the publication reference and set it explicitly as **verified** in order to avoid silly mistakes, such as importing using the wrong PubMed identifier. An unverified publication reference is not visible in the system except in the curator's "Unverified" page. This means that it is not visible in lists and in search results.

Once the publication reference is **verified** it becomes visible to all.

A curator should therefore verify a publication reference immediately after fetch. Another approach is to go to the "Unverified" page, where all publications with a label that matches the curator's labels will appear, and verify the publications there.