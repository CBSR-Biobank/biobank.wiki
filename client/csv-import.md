> [[Wiki|Home]] ▸ **Client CSV Import**

# Biobank CSV Import

The CSV Import capability allows a user to import biosample data into
Biobank. This data can come from legacy samples or an automated task
such as processing specimens on a TECAN robot. The information to be
imported is stored from separate CSV files, where each CSV file
contains multiple columns that specify the information to import.

The following types of import are supported:

* [[Patients|patient-csv]]
* [[Shipments|shipment-csv]]
* [[Specimens|specimen-csv]]
* [[Collection event attributes|collection-event-attributes-csv]]

The maximum number of rows allowed in each worksheet is 10,000.

The information in the CSV file is verified against the database
before any of it is saved to the database. If errors are found the
user is informed of the errors. It is up to the user to fix the errors
and then make another attempt to import the file.
