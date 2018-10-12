## Publication reference

The publication reference is the entry in the database that represents a publication. There should be only one such reference for each publication in the database. The publication reference contains title, authors, bibliographic data, abstract, and labels.

### Adding by fetching

Publication references should preferably be added by the "fetching data" method, whereby a Digital Object Identifier (DOI) or PubMed identifier (PMID) is used to fetch the publication reference data from external services. This methods checks whether the DOI or PMID already exists in the database, avoiding multiple copies.

There is an [API call](Use-API-fetch) for using this feature in a script.

### Adding manually

Publication references can be added manually by filling in a form. This is for publication that have neither a DOI nor a PMID.

### Multiple copies

Multiple copies of a publication reference may be created by mistake, for example when adding a reference manually that in fact has already been added. There is currently no simple automated way to discover and handle this. One has to select which reference to keep, add any relevant data from the other copy to it, and delete the other copy manually.

### Preprints

Refrain from adding preprints or publication references which have not yet got a DOI or PMID. When such a publication is added using the DOI or PMID, the old copy will remain.

## Labels

Labels are used to classify publication references. A common use case is to denote the facility(-ies) that a publication is associated with. Labels may also be used to tag references that are incomplete, or any other classification purpose that may be useful.

## Blacklisting

The ordinary delete operation simply removes the publication reference and all its data from the database.

The blacklist operation does the same. In addition, a note is made in the database of the DOI and/or PMID of the publication reference. This is checked to prevent that publication from being fetched again, for example by automatic fetch procedures. The blacklisting can be overridden manually by ticking the checkbox in the fetch page.

## Curator account

A curator account is associated with one or a few labels which represent the facility(-ies) which the curator is responsible for. A curator can add and remove the his/her own labels to any publication.

A curator cannot change labels for other facilities. If the curator thinks another label has been wrongly given to a publication, that curator will have to discuss it with the responsible other curator, or with the site admin.

## Curator labels

A curator account can be associated with one or more labels, for example the facility(-ies) for which the curator is responsible. A curator can add and remove only his/her own labels to any publication reference.

A curator cannot change other labels. If the curator considers another label to be wrongly associated with a publication, this will have to be raised with the relevant other curator, or with the site admin.