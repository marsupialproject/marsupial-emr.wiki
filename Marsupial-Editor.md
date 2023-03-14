# Menu
## File
### Open EMR Database
Opens an EMR database file (‘.db’) containing patient charts. Several EMR database files are distributed with Marsupial EMR. 

Blank.db – a database without any patient data in it. This is a good place to start if you’re familiar with using Marsupial EMR.

Starter.db – a database with one patient in it and some example data. This is a good place to start if you’ve never created a patient before.

Demo.db – a database with multiple example patients and a lot of example data. This is a good reference to understand how to setup patient charts.

To create a new EMR database, simply make a copy of one of the above files and rename it to something new.

### Open Medication Library Database
Opens a Medication Library database file (‘medlibrary.db’) containing barcode scannable medications. You can add, edit, and delete medications for use with barcode medication administration. Medlibrary.db is located in the Marsupial EMR directory. It’s recommended to make a backup of this file before editing. See the [Medication Library](#medication-library) section for more information on editing the medlibrary.

# Toolbar
## Patient
### Open Chart
Opens the selected patient’s chart for editing. You can also double click a patient to open the chart. The currently opened chart will display in the status bar.

### New Patient
Creates a new patient chart in the database. 

MRN must be a number and a maximum of 9 digits. 

Age is a numeric value with age units defining the units (e.g. Age: 85 Age Units: y/o). Marsupial defines the patient age instead of birth year to avoid modifying dates and wristbands every academic year. The birth month and day are specified, but not the year. DOB will be shown as MM/DD/XX when viewed in Marsupial EMR. 

Days Admitted specifies the number of days the patient has been in the hospital or care environment. Marsupial uses a relative date system to avoid modifying dates every time a simulation or lab is run. The admit date will be calculated by subtracting the number of Days Admitted from today’s date. A value of 0 for Days Admitted specifies the patient arrived today. A value of 1 for Days Admitted specifies the patient arrived yesterday. A value of 20 for Days Admitted specifies the patient arrived 20 days ago, and so on.

Physician specifies the attending provider’s name. This can be formatted however you like (e.g. Brian Reed or Brian Reed, MD, or Reed, Brian, or Reed, Brian MD)

Diagnosis specifies the admitting complaint or diagnosis.

Allergies specifies any allergies the patient may have. Enter NKDA if no allergies are present.

Enable patient determines if the patient is visible in the Marsupial EMR Patient List tab. This should be checked in most cases. If you wish to hide a patient, or display a new patient mid-sim, uncheck this.

### Edit Patient
Allows editing of a previously created patient. 

### Delete Patient
Deletes a patient. A confirmation box will pop up when a patient is deleted. If confirmed, you will be asked if you’d like to delete all related patient data for this patient. This will delete all data in the EMR database associated with this patient’s MRN (orders, results, etc.). This is recommended, otherwise the data will only be modifiable if you recreate a patient with the same MRN.

### Copy Patient
Copies a patient and all associated data (orders, results, etc.) to a new patient. Enter the new patient demographic information, including a new name, age, MRN, etc. ***You must edit all MAR entries to associate to the new order IDs that are created during the copy process. This is not automated unfortunately.***

## Notes
### New Note
Creates a new note entry. The MRN is automatically entered. The date is a relative date, as explained in the [New Patient](#new-patient) section. The note time must be entered as a 24-hour time with a colon (e.g. 15:26). The note type (e.g. Physician Progress Note, History and Physical, Nursing Note) and Discipline (e.g. Nursing, Cardiology) will depend on the type of note. The author can be formatted however you like (e.g. Brian Reed or Brian Reed, MD, or Reed, Brian, or Reed, Brian MD).

Enable note determines if the note is visible in Marsupial EMR. This should be checked in most cases. If you wish to hide a note, uncheck this.
It’s recommended to write the text of the note in a word document and paste it into the note text box.

### Edit Note
Allows editing of a previously created note. 

### Delete Note
Deletes the selected note.

### Copy To
Creates a copy of the selected note. You can choose which patient chart to copy the note to. The current patient will be selected by default. The note can be edited after copying. This can speed up the process of creating new notes.

## Orders
### New Order
Creates a new order entry. Every order will have an Order ID created automatically. Medication orders will use this to link to MAR entries for specific medication administration events.

The MRN is automatically entered. The date is a relative date, as explained in the [New Patient](#new-patient) section. The note time must be entered as a 24-hour time with a colon (e.g. 15:26). ***For medication orders, the date and time is the time of the order, not the time the medication is due. Due times are specified under the MAR tab.***

The order type can be selected from some pre-defined options (e.g. Medications, Laboratory, Respiratory) or custom order types can be manually entered. All Medications and Advanced Directive orders must use the pre-defined types because program logic depends on identifying these order types to show data elsewhere. 

The description is the text of the order. For medications, this must match the generic name of the medication entered in medlibrary.db and any associated MAR entries. For advanced directives, the description will be shown in the patient info bar in Marsupial EMR next to Code Status (e.g. DNR-CCA). If no advanced directive order is specified, a Code Status of Full Code will be displayed.

The comment is any additional information you’d like to be shown to students when viewing the order. This can be parameters (e.g. hold if HR < 60, an insulin sliding scale) or instructions. For medication orders, the comment will be carried over and shown on the MAR.

The status specifies whether the order is active, completed, or discontinued. Currently this is not used and only Active is accepted.

Enable order determines if the order is visible in Marsupial EMR. This should be checked unless you wish to enable the order during the sim using Marsupial Instructor. For medications, if an order is disabled, it will not show on the MAR.

Medication orders have additional options that must be entered. For a medication order to show on the MAR, a medication order is required which must be enabled AND at least one MAR entry linked to the order must be created. Refer to the MAR section for more information.

Route is either Enteral or Parenteral. This is used during barcode scanning and determines whether, for example, pills or vials can be accepted as valid medications.

Admin Route is the specific enteral or parenteral route the medication is given (e.g. PO, IV Push).

Dose is the numeric amount of medication to be administered. Decimals are supported, but other characters are not (like ‘1,000’, or ‘5/325’ for a combination medication). If a dose is variable and the student is expected to type it in during administration (e.g. sliding scale insulin), leave the dose field blank and enter the accepted range in the order comment.

Units are the units associated with the dose (e.g. mg, mL). Many predefined options are available, but custom units can be typed in. It’s highly recommended to use the pre-defined options if possible.

Frequency is how often the medication should be given.

Interval defines whether the medication is Scheduled, PRN, or Continuous. Scheduled meds are meds with a specific due time. PRN meds are given as needed and do not have a specific due time. Continuous meds are continually administered and do not have a specific due time.

### Edit Order
Allows editing of a previously created order. 

### Delete Order
Deletes the selected order.

### Copy To
Creates a copy of the selected order. You can choose which patient chart to copy the order to. The current patient will be selected by default. The order can be edited after copying. This can speed up the process of creating new orders. A new Order ID will be generated when the new order is saved.

## Results
The display order of results in Marsupial EMR is dependent on premade database entries. These are created whenever a new patient is created. These will be listed as Date 0 Time 00:00. Do not edit or delete these. These are created for Hematology and Chemistry panels to set the display order in the EMR. Other lab types will display in the order they are entered into the database.

### New Result
Creates a new result entry. Each lab result (e.g. Hgb 14.7) is one entry, therefore a Hematology panel will require multiple result entries. 
The MRN is automatically entered. The date is a relative date, as explained in the [New Patient](#new-patient) section. The result time must be entered as a 24-hour time with a colon (e.g. 15:26). All results with the same date and time will display in one result column in Marsupial EMR.

The lab category (e.g. Hematology) and lab type (e.g. Hemoglobin, Hematocrit) will depend on the type of result. Many predefined categories and types can be selected, but custom ones can be typed in.

Result is the alphanumeric data of the lab result (e.g. 14.5, Positive, 3+).

Range is the normal range of the associated lab result. Many predefined options are available, but custom ranges can be typed in. It’s highly recommended to use the pre-defined options if possible. 

Abnormal specifies whether the result is out of range or not. This is currently ignored. 

Order ID specifies the order the lab should be associated with. This is currently ignored and anything can be entered.

Enable Result determines if the result is visible in Marsupial EMR. This should be checked unless you wish to enable the result during the sim using Marsupial Instructor.

### Edit Result
Allows editing of a previously created result. 

### Delete Result
Deletes the selected result.

### Copy To
Creates a copy of the selected result. You can choose which patient chart to copy the result to. The current patient will be selected by default. The result can be edited after copying. This can speed up the process of creating new results.

### New Panel
Creates a new result panel. Each lab result (e.g. Hgb 14.7) is one entry, therefore a Hematology panel will require multiple result entries. Use this to automatically create all the entries for a type of panel. Currently only Hematology and Chemistry panels are supported. Use this to significantly speed up result creation.

## Imaging
Each image entry can show a narrative interpretation along with an actual image file. The image files are stored in the images folder in the Marsupial EMR folder. Supported file types include jpg, jpeg, png, bmp, and gif. Images will be scaled to fit the EMR window.

### New Image
Creates a new image entry. 

The MRN is automatically entered. The date is a relative date, as explained in the [New Patient](#new-patient) section. The image time must be entered as a 24-hour time with a colon (e.g. 15:26). The image type (e.g. EKG, X-Ray) can be selected from multiple predefined options, or a custom image type can be typed in. 

Filename specifies the name of the image in the Marsupial EMR/images folder that will be displayed. Enter only the filename (e.g. photo.jpg). The nophotospecified.png file will be populated by default. This is just a white square if you don’t want an image to display.

Interpretation is the narrative interpretation or text you wish to accompany the image.

Enable image determines if the image is visible in Marsupial EMR. This should be checked unless you wish to enable the image during the sim using Marsupial Instructor.

### Edit Image
Allows editing of a previously created imaging entry. 

### Delete Image
Deletes the selected imaging entry.

### Copy To
Creates a copy of the selected imaging entry. You can choose which patient chart to copy the imaging entry to. The current patient will be selected by default. The imaging entry can be edited after copying. This can speed up the process of creating new imaging entries.

## Flowsheet
The display order of flowsheet data in Marsupial EMR is dependent on premade database entries. These are created whenever a new patient is created. These will be listed as Date 0 Time 00:00. Do not edit or delete these. These are created for many rows to set the display order in the EMR. Custom flowsheet rows will display in the order they are entered into the database.

### New Vitals/Assessment
Creates a new flowsheet entry. Each flowsheet cell (e.g. Heart Rate 76, or Orientation disoriented to time ) is one entry, therefore a set of vital signs or a neurological assessment will require multiple flowsheet entries. Not every cell for every column needs an entry, only flowsheet cells you wish to show data in require a flowsheet entry.

The MRN is automatically entered. The date is a relative date, as explained in the [New Patient](#new-patient) section. The time must be entered as a 24-hour time with a colon (e.g. 15:26). All flowsheet data with the same date and time will display in one flowsheet column in Marsupial EMR.

The flowsheet category (e.g. Vitals, Neurological) and field (e.g. Heart Rate, Orientation) will depend on the type of flowsheet data. Many predefined categories and fields can be selected, but custom ones can be typed in.

Data is the alphanumeric data of the flowsheet cell (e.g. 76, disoriented to time).

Units are the units associated with the flowsheet data. Vitals flowsheet data will often have units, (e.g. bpm, mmHg, mL) while assessment data will often not and can be left blank. Many predefined options are available, but custom units can be typed in. It’s highly recommended to use the pre-defined options if possible. 

### Edit Vitals/Assessment
Allows editing of a previously created flowsheet entry. 

### Delete Vitals/Assessment
Deletes the selected flowsheet entry.

### Copy To
Creates a copy of the selected flowsheet entry. You can choose which patient chart to copy the result to. The current patient will be selected by default. The flowsheet entry can be edited after copying. This can speed up the process of creating new flowsheet data.

## MAR
MAR entries define specific medication administration events for the MAR, including scheduled doses of meds, administered doses, and held doses. Every MAR entry must be associated with a medication order (i.e. the OrderID). Each medication order may have multiple MAR entries associated with it. For example, if there’s an order for scheduled metoprolol 50mg twice daily, two MAR entries must be created that each reference the order’s OrderID. The first MAR entry could be for 09:00, and the second entry could be for 21:00, for example. The MAR entry for that order will only be displayed if the order is enabled. Data will be pulled from the associated order, like the Comment field.

Every medication you wish to be able to administer must have a MAR entry, even PRN and Continuous meds.

### New MAR
The MRN is automatically entered. The date is always 0, indicating today, since the MAR only shows medications for today. The MAR time must be entered as a 24-hour time with a colon (e.g. 15:26). The time is the time the medication is due.

The OrderID is the medication order the MAR entry is associated with. The OrderID is listed for each order on the Orders tab.

The generic name is the generic name of the medication. It must match the generic name of the medication entered in medlibrary.db and the associated order. The brand name can be entered but is not currently used.

Dose is the numeric amount of medication to be administered. Decimals are supported, but other characters are not (like ‘1,000’, or ‘5/325’ for a combination medication). If a dose is variable and the student is expected to type it in during administration (e.g. sliding scale insulin), leave the dose field blank and enter the accepted range in the order comment.

Units are the units associated with the dose (e.g. mg, mL). Many predefined options are available, but custom units can be typed in. It’s highly recommended to use the pre-defined options if possible.

Route is either Enteral or Parenteral. This is used during barcode scanning and determines whether, for example, pills or vials can be accepted as valid doses.

Admin Route is the specific enteral or parenteral route the medication is given (e.g. PO, IV Push).

Frequency is how often the medication should be given.

Interval defines whether the medication is Scheduled, PRN, or Continuous. Scheduled meds are meds with a specific due time. PRN meds are given as needed and do not have a specific due time. Continuous meds are continually administered and do not have a specific due time.
Scheduled meds must have a time entered, as they have a due time. PRN and Continuous meds do not have a due time, but a time must still be entered. Any time can be entered, and it will be ignored.

Administered specifies whether a MAR entry was given, not given, or held. MAR entries must have Administered marked ‘No’ to be able to administer them.

Admin Time is the time the MAR entry was administered (i.e. given or held). If the MAR entry was not administered yet, this can be left blank.

### Edit MAR
Allows editing of a previously created MAR entry. 

### Delete MAR
Deletes the selected MAR entry.

### Copy To
Creates a copy of the selected MAR entry. You can choose which patient chart to copy the order to. The current patient will be selected by default. The MAR entry can be edited after copying. This can speed up the process of creating new MAR entries. The Order ID must be edited after copying if it will be associated with a different order.

# Medication Library
### Open Med Library
Opens a Medication Library database file (‘medlibrary.db’) containing barcode scannable medications. You can add, edit, and delete medications for use with barcode medication administration. medlibrary.db is located in the Marsupial EMR directory. It’s recommended to make a backup of this file before editing.

### New Med
Barcode is the alphanumeric data of the barcode for the medication. Each medication package/form must have a unique barcode (i.e. furosemide 10mg tablet, 20mg tablet, and 100mg vial all have different barcodes). You can type in the barcode or just scan the medication with the cursor in the barcode box.

The generic name is the generic name of the medication. The medication order and the MAR entry must match this generic name. 

Dose is the numeric amount of medication in the package. Decimals are supported, but other characters are not (like ‘1,000’, or ‘5/325’ for a combination medication). Marsupial EMR supports multi-package scanning (e.g. scan two 10mg tablets for a 20mg order). 
Units are the units associated with the dose (e.g. mg, mL). Many predefined options are available, but custom units can be typed in. It’s highly recommended to use the pre-defined options if possible.

Route is either Enteral or Parenteral. This is used during medication administration and determines whether, for example, pills or vials can be accepted as valid doses for an order. 

Medication form specifies the physical form the medication is in (e.g. tablet, capsule, vial). Many predefined options are available, but custom units can be typed in. It’s highly recommended to use the pre-defined options if possible.

### Edit Med
Allows editing of a previously created med entry. 

### Delete Med
Deletes the selected med entry.


