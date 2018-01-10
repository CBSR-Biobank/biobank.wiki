> [[Wiki|Home]] ▸ [[Client CSV Import|csv-import]]  ▸ **Patients**

# Patient CSV Import

The columns required in this CSV file are:

Column Number | Column Label    | Value required/ optional  | Format(s)                        | Description
--------------|-----------------|---------------------------|----------------------------------|------------
1             | Study           | Required                  | Text                             | The short name given to the study this patient belongs to.<br>*This study must already exist in Biobank.*
2             | Patient number  | Required                  | Text - numbers, letters, or both | The patient number assigned to this patient.<br>*This number must in Biobank, and be less than or equal to 100 characters.*
3             | Enrollment Date | Optional                  | <code>YYYY-MM-DD HH:MM</code>    | The date (and time) the patient was enrolled in the study.<br>*If not specified then this date defaults to `1970-01-01 00:00`.*
4             | Comment         | Optional                  | Text                             | The comment to apply to this patient.<br>*There is no size limit.*

## Template file

Here is a link to download a template CSV file: [template](files/Biobank_patient_import_template.csv)
