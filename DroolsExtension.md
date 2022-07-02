>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license.

# Introduction
This extension adds support, especially custom quality rules, for **JBoss Drools source code** delivered in the form of **.drl files**. 

# In what situation should you install this extension?
When your Java application contains .drl files.

# JBoss Drools versions compatibility

This extension is compatible with all recent versions of JBoss Drools.
As far as the .drl file format is preserved, this extension will work fine.
Versions encountered in the field:
* JBoss Drools 5.6.0
* JBoss Drools 6.3.0

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.0.0 to 8.2.6, and will be also in future versions.
It relies on UA engine and MAv2 (metric assistant).
It not use yet Extension SDK.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2, CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.
If installed after a first JEE snapshot, the specific quality rules must be imported from Dashboard Service prior the first snapshot with JBoss Drools rules:
* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique Import Assessment Model is sufficient.

# Operation instructions

## Source preparation and analysis configuration instructions

Before each analysis, a **source preparation operation** is required to make the .drl file ready for UA parsing.
* Extract the .drl files from the source code delivery : .drl files may be spread in multiple folders, along with Java source code.       
* Copy the files in **input** folder of preprocessor.       
* Run preprocessor.       
* Select the **output** folder as part of a DMT package (existing or new package), of type **Files on you file system**.       
* Add **manually an Analysis Unit**, of type Universal Analyzer, selecting **JBoss Drools language**.       
* Select the root of DMT package files in Deploy folder.       

## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save JBoss Drools objects in the Analysis Service.
  * This task produces a log file, important to check.       
* MAv2 (Metric Assistant) will decorated these objects with additional properties.       
  * This task produces a log file, important to check.       
* At snapshot time, the framework will computed JBoss Drools quality rules for these object types.       
  * This task writes records in mytriplet_local.dss_history table, important to check in case of issue.       

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed        
Following 2 Warning are harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'DROOLSWhenClause' has been detected         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'DROOLSThenClause' has been detected

* Check Analysis Unit content
  * Check at least that the Number of .drl files is equal with the DMT package content
  * Check that you have a decent number of JBoss Drools rules
  * WhenBlock, ThenBlock cannot be zero
  * Global variable could be zero
In case of mismatch, there is likely a parsing error.
- Check that the source code in Deploy folder **has been preprocessed**.
- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml regexp if needed.

# What results can you expect?

New quality rules will be visible in CAST Dashboards.
They are contributing to 7 different Technical Criteria as follow:

## List of quality rules - per technical criteria

| 61004       | Architecture - OS and Platform Independence         | 
| ------------|:----------------------------------------------------|
| 2978000     | DROOL: Don’t load artifacts in the rule conditions  |

| 66009       | Architecture - Reuse                                | 
| ------------|:----------------------------------------------------|
| 2978002     | DROOL: Avoid too many duplicated rules              |

| 61006       | Documentation - Style Conformity                    | 
| ------------|:----------------------------------------------------|
| 2978004     | DROOL: Avoid rules with more than 20 lines of code  |

| 61028       | Documentation - Volume of Comments                  | 
| ------------|:----------------------------------------------------|
| 2978006     | DROOL: Avoid undocumented rules                     |
| 2978008     | DROOL: Avoid rules with low comment vs. code ratio  |

| 61015       | Programming Practices - File Organization Conformity| 
| ------------|:----------------------------------------------------|
| 2978010     | DROOL: Avoid more than 5 rules in 1 DRL file     |

| 61024       | Programming Practices - Structuredness              | 
| ------------|:----------------------------------------------------|
| 2978024     | DROOL: Avoid using Globals inside the WHEN portion  |
| 2978026     | DROOL: Do not use the FROM keyword                  |
| 2978028     | DROOL: Avoid too many evals                         |
| 2978030     | DROOL: Avoid conditional evals                      |
| 2978032     | DROOL: Avoid too many OR statements                 |

| 66069       | Programming Practices - Unexpected Behavior         | 
| ------------|:----------------------------------------------------|
| 2978034     | Avoid using logging inside the rules                |

# Known issues

quality rules are computed at low level (DROOLSRULE level, or DROOLSWhenClause / DROOLSThenClause), whereas the scope is 1000007;"sourceFile";"File which contains source code".        



# Limitations and potential enhancements

- integrate preprocessing with **automatic launch.bat** (.drl files inside a Java folder structure), or move the parsing to an **SDK extension** (instead of proprocessor + LanguagePattern.xml)
- enhance Quality Rules **descriptions** (rational, scope, sample, ...)
- Move Quality Rules from MAv2 to **SDK-computed properties**
- Merge **other quality rules** from Martin L.' package (2011 for Pxx)
- Add **Technical Sizes** (#JBoss Drools files, #JBoss Drools rules, #JBoss Drools global variables)
- Add **links to Java objects** (package, imports, others ?)
- Define a **custom functional size**, if this makes sense


## Release Notes

## Version 1.0.1 Release Notes
* Initial publication, after several private tests
* Packaging of legacy version with 11 quality rules from ACME project (UK)

## Version 1.0.2 Release Notes
* Fix in SQL procedure diag_drl_doc002 for QR “DROOL: Avoid undocumented rules” - ticket 20253     
   This fix eliminates false-positives for that quality rule.     