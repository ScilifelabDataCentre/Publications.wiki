This is a description of how the database system is to be maintained by the curators. A [curator](../wiki/Terms-explained#curator) may add, edit or delete any publication reference. These instructions are valid for the  [SciLifeLab publications system (for facilities)](https://publications.scilifelab.se/), but should also generally apply to other instances.

Please note:

- All publication references are visible to the world.
- Only publications that have actually used your facility's resources should be included. If a scientist in the facility has published work that did **not** use the facility, then it should not be included.
- One publication should have only one reference (record) in the database. Do not create duplicates.
- The curator accounts (email addresses) are visible only to other curators, not the world.
- All edits of a publication reference are logged with information on who did what when.
- The feature `verified` has been removed. All added publications are visible immediately.

## Check labels

- [Labels](../wiki/Terms-explained#label) are used to denote the SciLifeLab facilities that were involved in the work for the publication. (This may be different in other instances of the system.)

- Each label also has a [qualifier](../wiki/Terms-explained#qualifier), which denotes what role the facility had in the publication.

- Check which labels your account is associated with. Your labels are shown on the page for you account; click your account name in the top menu after logging in. Only the admin can change which labels a curator may assign.

- The existence of a label in the system is controlled by the [admin](). Only the [admin](../wiki/Terms-explained#admin) can add, edit or delete a label as such.

## Check previous publications

- Go through the list of already loaded publication references for your labels. Are they correct? Are the qualifiers of the labels correct? Edit the publication if not.

- If an existing publication lacks your label, then just edit the publication to add your label with the appropriate qualifier.

- If a publication is incorrectly associated with a label that you have not been assigned to, then you need to contact the person(s) assigned to that label.

- Is a publication totally irrelevant to this database? Then use the blacklist button. This will delete it and flag it using the PMID/DOI so that it is not loaded again.

## Add new publications

- To add a new publication reference, use the page "[Fetch data for publication](https://publications.scilifelab.se/fetch)" (also reached via the top menu item "Publications" -> "By fetching data"), which allows import of data using just the PubMed identifier (PMID) or the Digital Object Identifier (DOI). If a publication with that PMID or DOI already exists, it will not be loaded again in order to avoid duplicates in the database.

- When you fetch or add a publication, you should check which of your label(s) that are to be associated with the publication, and which qualifier to use. This can also be edited later.

- Do not use the "[Add page](https://publications.scilifelab.se/add)" for a pre-print publication which currently has no PMID/DOI, but will get one once it has been published. You will have to wait until it has obtained a PMID/DOI. The only publications that may be added without PMID/DOI are those that will never get one, such as some conference proceedings abstracts.