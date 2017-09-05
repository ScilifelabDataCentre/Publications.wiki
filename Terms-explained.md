Below are explanations of some terms used in the Publications system.

### [Blacklist](#Blacklist)

The blacklist is a list of PubMed identifiers and DOI's of publication references that should not be present in the database. The idea is that a curator should be able to decide that a specific publication reference is clearly irrelevant for the database, remove the entry from the database, and simultaneously make sure that it does not get added at a later stage.

Automatic import procedures must not add publication references that are present in the blacklist.

A curator may override a blacklist entry by explicitly checking an input box in the fetch page. This is to allow rescinding a previous decision, and should be used with care.

### [Delete](#Delete)

A publication reference may be deleted, in which case all its information is removed from the database, as expected. There is nothing to stop this publication reference from being added again. This is the main difference between deleting and blacklisting, where a record of the publication reference is kept in a separate list, in order to stop it from being added again.

### [Override](#Override)

If a blacklist entry has been determined to be wrong, or the policy has changed, then a previously blacklisted publication reference may be fetched if the curator checks the override input box in the fetch page.

### [Verified](#Verified)

A publication reference may be in one of two different states: **verified** and **unverified**.

When a publication reference is fetched, it is automatically set as **unverified**. The idea is that a curator must check the publication reference and set it explicitly as **verified** in order to avoid silly mistakes, such as importing using the wrong PubMed identifier. An unverified publication reference is not visible in the system except in the curator's "Unverified" page. This means that it is not visible in lists and in search results.

Once the publication reference is **verified** it becomes visible to all.

A curator should therefore verify a publication reference immediately after fetch. Another approach is to go to the "Unverified" page, where all publications with a label that matches the curator's labels will appear, and verify the publications there.