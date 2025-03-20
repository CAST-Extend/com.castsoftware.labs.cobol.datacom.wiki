Welcome to the com.castsoftware.labs.cobol.datacom wiki!


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for creating links between **Cobol Programs** and **CA Datacom Database** objects.
Use it along with extension `com.castsoftware.uc.ca.ideal.and.datacom` for the analysis of CA Datacom objects (Datacom Dataview and/or Datacom Table).    

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains MetaCOBOL or Cobol Programs accessing CA Datacom Database, use this extension.

Use Cases of Extension:
- 
This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits. Imaging is supported.
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3, and will be also in future versions.
It relies on Extension SDK.  It implements an application level extension point.   
Furthermore, it has been tested with:    
- CAST AIP 8.3.28
- CAST AIP 8.3.31

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):


This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.
Manual deployment of COBOL parametrizatin file:  
**Merge** the `Parametrization_Cobol_onlydbentry.xml` from "ToBeDeployedToMainframeAnalyzerCOBOLParam" folder in extension folder to : %CASTINSTALLATIONFOLDER%\configuration\parametrization\Cobol     in case of Mainframe Analyzers embedded in AIP usage.    
or 
%Programdata%\CAST\CAST\Extensions\com.castsoftware.mainframe.1.0.0-funcrel\configuration\parametrization\Cobol in case of Mainframe Analyzers extension usage.
In case of existing parametrization, **merge** the new parametrization (2 rules for DBNTRY program calls) with existing configuration.   

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Note:
1. Use the CA Ideal and Datacom extension to analyse CA Datacom *.DVW source files.
https://extendng.castsoftware.com/#/extension?id=com.castsoftware.uc.ca.ideal.and.datacom&version=latest

<a name="analysis"></a>
## Analysis processing
End application step creates link between Cobol Programs and CA Datacom Dataview objects.

## Checks to be performed upon analysis
As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error   (Python Traceback) 
     this log is stored in Log folder, along with the Mainframe Analyzers job logs 

Application Extension log location (when run from CMS):
![CMS execute Analysis task dialog](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/Run_analysis_pointer_to_log.png)

Sample log with correct execution and links found:   
![Log_sample](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.datacom/blob/main/Sample_End_application_Log.JPG)

<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
## List of custom objects
none   

<a name="links"></a>
## List of links   

In case of MetaCOBOL Datacom statements, the target object is a `DATACOM Dataview`, brought by the extension [CA Ideal and CA Datacom](https://extend.castsoftware.com/#/extension?id=com.castsoftware.uc.ca.ideal.and.datacom&version=latest).
See [List of custom objects](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/wiki#objects) and [Model diagram](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/wiki#ca-ideal-and-ca-datacom-metamodels-diagram)

In case of COBOL programs using DBNTRY calls, the target object is a `DATACOM Table`,  brought also by the extension [CA Ideal and CA Datacom](https://extend.castsoftware.com/#/extension?id=com.castsoftware.uc.ca.ideal.and.datacom&version=latest).

The exact list of links supported is following:   

| link type       | Caller type     | Callee type        | Detection pattern (as of v1.1.0)                             | 
| ----------------|:----------------|:-------------------|:-------------------------------------------------------------|
| accessLink      | Cobol Program   |  DATACOM Dataview  | DATAVIEW DataviewName                                        |
| accessLink      | Cobol Section   |  DATACOM Dataview  | LOCATE DataviewName                                          |
| accessLink      | Cobol Paragraph |  DATACOM Dataview  | LOCATE DataviewName                                          |
| accessReadLink  | Cobol Section   |  DATACOM Dataview  | READ DataviewName                                            |
| accessReadLink  | Cobol Paragraph |  DATACOM Dataview  | READ DataviewName                                            |
| accessWriteLink | Cobol Section   |  DATACOM Dataview  | WRITE DataviewName                                           |
| accessWriteLink | Cobol Paragraph |  DATACOM Dataview  | WRITE DataviewName                                           |
| accessWriteLink | Cobol Section   |  DATACOM Dataview  | REWRITE DataviewName                                         |
| accessWriteLink | Cobol Paragraph |  DATACOM DataView  | REWRITE DataviewName                                         |
| accessWriteLink | Cobol Section   |  DATACOM DataView  | UPDATE DataviewName                                          |
| accessWriteLink | Cobol Paragraph |  DATACOM DataView  | UPDATE DataviewName                                          |
| useDeleteLink   | Cobol Section   |  DATACOM DataView  | DELETE DataviewName                                          |
| useDeleteLink   | Cobol Paragraph |  DATACOM DataView  | DELETE DataviewName                                          |
| useInsertLink   | Cobol Section   |  Table Short Name  | DBNTRY call with 'ADDIT'                                     |
| useInsertLink   | Cobol Paragraph |  Table Short Name  | DBNTRY call with 'ADDIT'                                     |
| useDeleteLink   | Cobol Section   |  Table Short Name  | DBNTRY call with 'DELET'                                     |
| useDeleteLink   | Cobol Paragraph |  Table Short Name  | DBNTRY call with 'DELET'                                     |
| accessReadLink  | Cobol Section   |  Table Short Name  | DBNTRY call with 'GETIT','GETPS','RDUBR','RDUKR','RDUKY', 'RDUKG', 'RDUID', 'RDULE', 'RDUKL','RDUNE','RDUNR','RDUNX','REDBR','REDKR','REDKY', 'REDKG', 'REDID', 'REDLE', 'REDKL','REDNE','REDNR','REDNX'     |
| accessReadLink  | Cobol Paragraph |  Table Short Name  | DBNTRY call with 'GETIT','GETPS','RDUBR','RDUKR','RDUKY', 'RDUKG', 'RDUID', 'RDULE', 'RDUKL','RDUNE','RDUNR','RDUNX','REDBR','REDKR','REDKY', 'REDKG', 'REDID', 'REDLE', 'REDKL','REDNE','REDNR','REDNX'     |
| accessLink      | Cobol Section   |  Table Short Name  | DBNTRY call with 'GSETL','GSETP','LOCBR','LOCKR','LOCKL', 'LOCKX', 'LOCKY', 'LOCNE','LOCNK','LOCNR','LOCNX'|
| accessLink      | Cobol Paragraph |  Table Short Name  | DBNTRY call with 'GSETL','GSETP','LOCBR','LOCKR','LOCKL', 'LOCKX', 'LOCKY', 'LOCNE','LOCNK','LOCNR','LOCNX'|
| useUpdateLink   | Cobol Section   |  Table Short Name  | DBNTRY call with 'UPDAT'                                                      |
| useUpdateLink   | Cobol Paragraph |  Table Short Name  | DBNTRY call with 'UPDAT'                                                      |
| accessLink      | Cobol Section   |  Table Short Name  | Unknown DATACOM Command                                      |
| accessLink      | Cobol Paragraph |  Table Short Name  | Unknown DATACOM Command                                      |



<a name="graphical"></a>
## Sample graphical view in Enlighten
![Cobol_To_Datacom](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.datacom/blob/main/Cobol_to_Datacom_All_Links.png)


![Cobol_To_Datacom_DBNTRY](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.datacom/blob/main/DBNTRY_Support.JPG)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements
None   

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.   
* Support of MetaCOBOL Datacom statements: DATAVIEW declaration, CRUD links for LOCATE, READ, WRITE, REWRITE, UDPATE, DELETE commands.    

## Version 1.1.0 Release Notes
* Support of CA Datacom/DB commands with DBNTRY calls in Cobol programs.   

## Version 1.1.1 Release Notes
* API Upgrade

## Version 1.1.2 Release Notes
* Added Linux compatability