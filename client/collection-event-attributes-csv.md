> [[Wiki|Home]] ▸ [[Client CSV Import|csv-import]]  ▸ **Collection Event Attributes**

# Collection Event Attributes CSV Import

The columns required in this CSV file are:

Column Number | Column Label    | Value required/ optional  | Format(s)                | Description
--------------|-----------------|---------------------------|--------------------------|------------
1             | Patient Number  | Required                  | Text                     | The patient number this specimen belongs to.<br>*Must already exist in Biobank.*
2             | Visit Number    | Required                  | Positive integer number. | The visit number to assign to the collection event.<br>*Must already exist in Biobank.*
3             | Attribute Name  | Required                  | Text                     | The name of the collection event attribute.<br>*Must already exist in Biobank.*
4             | Attribute Value | Required                  | Text                     | The value to assign this collection event attribute.<br>*See notes following this table.<br>The value must be less than or equal to 255 characters.*

The **Attribute value** depends on the **type** of the attribute being saved
(as configured in the study) and are as follows:

1. For type *Number*: the value can be a valid decimal number or integer.
1. For type *Text*: the value can contain numbers letters or both.
1. For type *Date*: the value has to be a string in the format
   `YYYY-MM-DD HH:MM`.
1. For type *Select Single*: the value can be the text corresponding to
   a valid selection.
1. For type *Select Multiple*: the value can contain the text of
   multiple valid selections delimited with a semicolon.

## Template file

Here is a link to download a template CSV file: [template](files/biobank_collection_event_attributes_import_template.csv)
