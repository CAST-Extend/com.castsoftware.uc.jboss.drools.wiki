# Introduction
This extension adds support, especially custom quality rules, for **JBoss Drools source code** delivered in the form of .drl files. 

# In what situation should you install this extension?
When your Java application contains .drl files.

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.0.0 to 8.2.6, and will be also in future versions.
It rely on UA engine and MAv2 (metric assistant).

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.
If installed after a first JEE snapshot, the specific quality rules must be imported from Dashboard Service prior the first snapshot with JBoss Drools rules:
* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique Import Assessment Model is sufficient.

# What results can you expect?

New quality rules will be visible in CAST Dashboards.
================ WIP below section need an update for the 11 QRs ===========================

They are all contributing to Technical Criteria **"Secure Coding - Input Validation"**.

## List of quality rules - per technical criteria

| 66062       | Secure Coding - Input Validation | 
| ------------|:---------------------------------|
| 2104820     | Avoid SQL injection vulnerabilities in PeopleCode ( CWE-89 ) |
| 2104822     | Avoid XSS injection vulnerabilities in PeopleCode ( CWE-79 ) |

