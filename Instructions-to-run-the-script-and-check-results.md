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
The script will produce the following csv files:

1. _Flowchart_exclusion_criteria_dispensing_gaba_preg_ 
2. _Flowchart_exclusion_criteria_dispensing_pregaba_preg_ 

These 2 objects contain the number of excluded dispensing/prescriptions per each of the exclusion criteria below:
* to be in the study period 
* to be in a spell (period in which the subject is observable)
* to be in the one year previous or during a pregnancy

> The last row of each of the above mentioned files contains the final number of dispensings/prescriptions included in the study. Please check that the number of dispensing/prescriptions is reasonable
<br/>
<br/>



***

3. _Flowchart_exclusion_criteria_dispensing_gaba_
4. _Flowchart_exclusion_criteria_dispensing_pregaba_

These **2 objects will not be produced for THL EFEMERIS and FISABIO** . <br/>
They contain the number of excluded dispensing/prescriptions per each of the exclusion criteria below:
* to be in the study period 
* to be in a spell (period in which the subject is observable)
* to have at least 12 months of data available before and after the prescription/dispensing for gabapentinoids

> The last row of each of the above mentioned files contains the final number of dispensings/prescriptions included in the study. Please check that the number of dispensing/prescriptions is reasonable
<br/>
<br/>

***

5.  _Flowchart_exclusion_criteria_gaba_
6.  _Flowchart_exclusion_criteria_pregaba_
7.  _Flowchart_exclusion_criteria_any_

These **3 objects will not be produced for THL EFEMERIS and FISABIO** . <br/>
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
8.  _Flowchart_exclusion_criteria_gaba_pregnancy_
9. _Flowchart_exclusion_criteria_pregaba_pregnancy_
10. _Flowchart_exclusion_criteria_any_pregnancy_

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
11.  _D4_proportion_per_component_pregnancy__**algo**_                      
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

These 7 files contain the columns :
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

12.  _D4_proportion_per_component__**algo**_                      
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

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
13.  _D4_proportion_per_algorithm_pregnancy__**algo**_                      
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

These 7 files contain the columns :
* * algorithm: "M1","S1","S2","S3","S4","S5","S6"
* * medication: "gabapentin" , "pregabalin", "any gabapentinoids"
* * Year at pregnancy start:        year in which the pregnancy started "2006-2012" , "2013-2019"
* * indication:        approved indication         string        """Epilepsy"",""Anxiety"",""Neuropathic pain"",""More than one"",""None""
* * numerator:      Number of pregnancies with the indication                  
* * denominator:        Number of pregnancies with a prescription of medication of interest with data for this component                
* * datasource:     name of the datasource as registered in the CDM_SOURCE datasource field

> **`Please check that the counts per strata seem reasonable`**

<br/>
<br/>


***

The following is produced only for DAPs with data on childbearing age women (ER, ARS, UOSL, SAIL, SNDS)


14.  _D4_proportion_per_algorithm__**algo**_                      
 > with **algo** that can take values :"M1","S1","S2","S3","S4","S5","S6"

These 7 files contain the columns :
* *  algorithm: "M1","S1","S2","S3","S4","S5","S6"
* *  medication: "gabapentin" , "pregabalin", "any gabapentinoids"
* *  Year at pregnancy start:        year in which the pregnancy started "2006-2012" , "2013-2019"
* *  indication:        approved indication         string        """Epilepsy"",""Anxiety"",""Neuropathic pain"",""More than one"",""None""
* *  numerator:      Number of pregnancies with the indication                  
* *  denominator:        Number of pregnancies with a prescription of medication of interest with data for this component                
* *  datasource:     name of the datasource as registered in the CDM_SOURCE datasource field



> **`Please check that the counts (numerator) per strata seem reasonable`**