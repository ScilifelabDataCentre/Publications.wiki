This is a description of how the database system is supposed to be maintained by the curators. A curator is an account that may edit any publication reference, explained [here in more detail](../wiki/Terms-explained#curator).

Note that edits are recorded in a log for all to see.

## Check labels

- Check which labels your account is associated with. Are these correct? Should you be associated with any other labels?

- Check [all labels](https://publications.scilifelab.se/labels) to make sure that there are no superfluous ones, and that they are complete.

- If anything needs to be fixed, contact the [site administrator](https://publications.scilifelab.se/contact). Curators cannot change labels.

## Check previous publications

- Go through the list of already loaded publication references that have been given your label(s). Are they correct? Edit the publication if not; you may change the association with your labels.

- If a publication is incorrectly associated (or not) with a label that you do not have, then you need to contact the person(s) for that label.

- Is a publication totally irrelevant to this database? Then use the blacklist button. This will delete it and flag it using the PMID/DOI so that it is not loaded again.

## Add new publications

- To add a new publication reference, use the [fetch page](https://publications.scilifelab.se/fetch), which allows import of data using just the PubMed identifier (PMID) or the Digital Object Identifier (DOI). If a publication with that PMID or DOI already exists, it will not be loaded again in order to avoid duplicates in the database. Your label(s) will be associated with the publication, if they weren't already.

- Do not use the [add page](https://publications.scilifelab.se/add) for a pre-print publication which currently has no PMID/DOI but will get one once it has been published. You will have to wait until it has obtained a PMID/DOI. The only publications that may be added without PMID/DOI are those that will never get one, such as some conference proceedings abstracts.

- When adding a new reference using PMID or DOI, the publication will be set as **unverified**. Make sure that the publication reference is correct before clicking on **Verify**. This to avoid garbage if the PMID or DOI was wrong, in which case the publication should just be deleted. The publication reference will not be searchable, nor is it counted, unless it has been verified.