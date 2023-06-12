<br/>

To run the script this is the checklist of what to do:
* Download the binary file (.zip) included in this release, extract the folder, and copy it to your server
* Open the to_run file.
* Modify the parameter _dirinput_  with the path of the folder where your istance is stored 
* Modify the parameter _dirpregnancy_ with the path of the folder where the output of the pregnancy algorithm is
* Select all the lines in the to_run files and run it

If the script produces any error please contact Olga Paoletti by email or github.


***
<br/>

### Check the results produced
If the script runs smoothly, you will find the results tables in the **g_export** folder and the same tables masked (with the lable "<5" masking small counts) in the **g_export_smallcountsremoved** folder. **You can decide which one upload on the DRE **
<br/>
<br/>
<br/>
The script will produce the following csv files :

1. _Table_number_of_pregnancies_

**This object will not be produced for THL EFEMERIS and FISABIO** . <br/>
This object contains the number of pregnancies detected by the pregnancy algorithm. We select only pregnacies of women between 15 and 49 years of age at start of pregnacy

<br/>
<br/>

***
2. _Table_number_of_women_and_pregnancies_

**This object will be produced for THL EFEMERIS and FISABIO only** . <br/>
This object contains the number of pregnancies detected by the pregnancy algorithm. We select only pregnacies of women between 15 and 49 years of age at start of pregnacy. It also contains the number of women aged 15-49 during the study period

<br/>
<br/>

***

3.  _Flowchart_exclusion_criteria_gaba_
4.  _Flowchart_exclusion_criteria_pregaba_
5.  _Flowchart_exclusion_criteria_any_

**These 3 objects will not be produced for THL EFEMERIS and FISABIO** . <br/>
They contain the number of excluded people per each of the exclusion criteria below:

* to have birth date and sex information
* to be a female
*  to receive at least one prescription/dispensing for pregabalin or gabapentin between the start and end dates
* to be aged between 15 and 49 years at the date of the prescription/dispensing for gabapentinoids 
* to be observable (criteria E F G and H refer to have at least a period in which the subject is observable)

> The last row of the flowchart contains the number of women included in the cohort of women of childbearing age

<br/>
<br/>

***
6.  _Flowchart_exclusion_criteria_gaba_pregnancy_
7. _Flowchart_exclusion_criteria_pregaba_pregnancy_
8. _Flowchart_exclusion_criteria_any_pregnancy_

These 3 objects contains the number of excluded people per each of the inclusion criteria below (criteria are different if the datasource has only pregnancy data or general data)

Inclusion criteria for DAPs with data on childbearing age women (ER, ARS, UOSL, SAIL, SNDS):

* to be in the cohort of women of childbearing age
* to have a pregnancy type of end (from prengnancy algorithm)
* to receive at least one prescription/dispensing for pregabalin or gabapentin during 12 months before LMP date through the end of the pregnancy
* to be aged between 15 and 49 years at the LMP date
<br/>

Inclusion criteria for DAPs with data only on pregnant women (EFEMERIS, FISABIO and THL):
* to be in the study period (2006-2019)
* to have a pregnancy type of end (from prengnancy algorithm)
* to be aged between 15 and 49 years at the LMP date 
* to receive at least one prescription/dispensing for pregabalin or gabapentin during the 12 months before LMP date throughout the pregnancy until the end of the pregnancy


> The last row of each flowchart contains the number of women included in the cohort of pregnant women

<br/>
<br/>

***
9. _Dispensing_linked_to_pregnancy_population_ 

This object contains the number of dispensing of gabapentin, pregabalin and any gabapentinoids linked to the pregnancies selected population

<br/>
<br/>

***
10. _Dispensing_linked_to_population_ 

This object contains the number of dispensing of gabapentin, pregabalin and any gabapentinoids linked to the women of childbearing age selected population

<br/>
<br/>

***

11.  _D4_proportion_per_component_pregnancy__**algo**                      
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6" (for more details on the 7 algorithms please read the SAP here: https://docs.google.com/document/d/1GzhVOHsd54pa50YciZmfEpzueUhMlIsk/edit?usp=share_link&ouid=113274855056352606638&rtpof=true&sd=true)

### Please for now check the tables with the  _M1 underscore since they are the main analysis ones. Later, if they are ok, you can go ahead checking also the other 6 tables (_S1,..., -S6) 

<br/>

These 7 files contain information on the specific components detected. The components are:

<br/>

-B   Indication indicator  <br/>
-C    Prescriber speciality  <br/>
-D    Primary care diagnoses <br/>
-E   Inpatient diagnoses <br/>
-F   Outpatient diagnoses  <br/>
-Fbis Hospital/specialist diagnoses unclassified  <br/>
-G   Emergency visit diagnoses  <br/>
-H   Exemption from co-payment/special   reimbursement status <br/>
-I   Prescribing/dispensing medications <br/>

Each DAP will contribute with some of these components (for more details see the SAP in the above link)

<br/>

 The columns in the files are :
* *  _component: "B","C","D","E","F","Fbis" ,"G","H","I"_
* *  _medication: "gabapentin" , "pregabalin", "any gabapentinoids"_
* *   _indication: "Epilepsy", ""Anxiety"", ""Neuropathic pain"", ""More than one"", ""None""_
* *   _numerator:        Number of pregnancies with the indication_
* *   _denominator:        Number of pregnancies with a prescription of medication of interest with data for this component_
* *   _datasource:        name of the datasource as registered in the CDM_SOURCE datasource field_

> **`Please check that the counts (numerator) per strata seem reasonable`**

<br/>
<br/>

***
The following csv are produced only for DAPs with data on childbearing age women (ER, ARS, UOSL, SAIL, SNDS)

12.  _D4_proportion_per_component__**algo**                   
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

### Please for now check the tables with the  _M1 underscore since they are the main analysis ones. Later, if they are ok, you can go ahead checking also the other 6 tables (_S1,..., -S6) 


<br/>

These 7 files contain the columns :
* *   _component: "B","C","D","E","F","Fbis" ,"G","H","I"_
* *   _medication: "gabapentin" , "pregabalin", "any gabapentinoids"_
* *   _indication: "Epilepsy", ""Anxiety"", ""Neuropathic pain"", ""More than one"", ""None""_
* *   _numerator:        Number of pregnancies with the indication_
* *   _denominator:        Number of pregnancies with a prescription of medication of interest with data for this component_
* *   _datasource:        name of the datasource as registered in the CDM_SOURCE datasource field_

> **`Please check that the counts (numerator) per strata seem reasonable`**

<br/>
<br/>


***
13.  _D4_proportion_per_algorithm_pregnancy__**algo**                   
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

### Please for now check the tables with the  _M1 underscore since they are the main analysis ones. Later, if they are ok, you can go ahead checking also the other 6 tables (_S1,..., -S6) 


<br/>

These 7 files contain the columns :
* * algorithm: "M1","S1","S2","S3","S4","S5","S6"
* * medication: "gabapentin" , "pregabalin", "any gabapentinoids"
* * Year at pregnancy start:        year in which the pregnancy started "2006-2012" , "2013-2019"
* * indication:        approved indication         string        "Epilepsy","Anxiety","Neuropathic pain","More than one","including neuropathic pain","including anxiety","including epilepsy","None"
* * numerator:      Number of pregnancies with the indication                  
* * denominator:        Number of pregnancies with a prescription of medication of interest with data for this component                
* * datasource:     name of the datasource as registered in the CDM_SOURCE datasource field

## Please note that the column indication contains also the levels: "including neuropathic pain","including anxiety","including epilepsy". They have been added in v1.4 to better describe the category ""More than one""


> **`Please check that the counts per strata seem reasonable`**

<br/>
<br/>


***

The following is produced only for DAPs with data on childbearing age women (ER, ARS, UOSL, SAIL, SNDS)


14.  _D4_proportion_per_algorithm__**algo**                      
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

### Please for now check the tables with the  _M1 underscore since they are the main analysis ones. Later, if they are ok, you can go ahead checking also the other 6 tables (_S1,..., -S6) 

<br/>

These 7 files contain the columns :
* *  algorithm: "M1","S1","S2","S3","S4","S5","S6"
* *  medication: "gabapentin" , "pregabalin", "any gabapentinoids"
* *  Year at pregnancy start:        year in which the pregnancy started "2006-2012" , "2013-2019"
* * indication:        approved indication         string        "Epilepsy","Anxiety","Neuropathic pain","More than one","including neuropathic pain","including anxiety","including epilepsy","None"
* *  numerator:      Number of pregnancies with the indication                  
* *  denominator:        Number of pregnancies with a prescription of medication of interest with data for this component                
* *  datasource:     name of the datasource as registered in the CDM_SOURCE datasource field

## Please note that the column indication contains also the levels: "including neuropathic pain","including anxiety","including epilepsy". They have been added in v1.4 to better describe the category ""More than one""

> **`Please check that the counts (numerator) per strata seem reasonable`**