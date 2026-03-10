# Mainframe Banking System

A sample enterprise-style **Mainframe Banking Application** built using **COBOL, DB2, CICS, and JCL**.
This project simulates a simplified banking system similar to those used on **IBM Mainframe (z/OS)** environments.

It demonstrates both **online transaction processing (CICS)** and **batch processing (JCL)**, which are common in large financial institutions.

---

# Features

* Account Creation
* Deposit and Withdrawal Transactions
* Balance Inquiry
* Batch Transaction Processing
* Daily Banking Reports
* DB2 Database Integration
* CICS Screen-based Transactions
* JCL Batch Job Automation

---

# Technology Stack

| Technology      | Purpose                       |
| --------------- | ----------------------------- |
| COBOL           | Business logic implementation |
| DB2             | Relational database storage   |
| CICS            | Online transaction processing |
| JCL             | Batch job execution           |
| VSAM (optional) | File-based storage            |

---

# Project Structure

```
mainframe-banking-system/
│
├── cobol/
│   ├── BANKACCT.cbl
│   ├── BANKTRAN.cbl
│   ├── BALINQ.cbl
│   ├── BATCHPROC.cbl
│   └── REPORTGEN.cbl
│
├── db2/
│   └── schema.sql
│
├── cics/
│   ├── BANKMAP.bms
│   └── BALMAP.bms
│
├── jcl/
│   ├── COMPILE.jcl
│   ├── RUNBATCH.jcl
│   └── RUNREPORT.jcl
│
└── README.md
```

---

# Database Schema (DB2)

```
BANK_CUSTOMER
-------------
ACCOUNT_NO
CUSTOMER_NAME
ADDRESS
BALANCE

BANK_TRANSACTIONS
-----------------
TRANS_ID
ACCOUNT_NO
TRANS_TYPE
AMOUNT
TRANS_DATE
```

---

# JCL Jobs

## Compile COBOL Program

```
 //COMPILE JOB (001),'COBOL'
 //STEP1 EXEC PGM=IGYCRCTL
 //SYSIN DD DSN=USER.COBOL(BANKTRAN),DISP=SHR
 //SYSLIN DD DSN=USER.LOAD(BANKTRAN),DISP=SHR
```

This job compiles the COBOL source program and creates the executable load module.

---

## Run Batch Transaction Job

```
 //BATCHJOB JOB (001),'BANK'
 //STEP1 EXEC PGM=BATCHPROC
 //STEPLIB DD DSN=USER.LOAD,DISP=SHR
```

Processes batch banking transactions.

---

## Run Daily Report Job

```
 //REPORT JOB (001),'BANK REPORT'
 //STEP1 EXEC PGM=REPORTGEN
 //STEPLIB DD DSN=USER.LOAD,DISP=SHR
```

Generates daily account balance reports.

---

# CICS Transactions

Example CICS operations included in the system:

| Transaction | Description               |
| ----------- | ------------------------- |
| BANKACCT    | Create new account        |
| BANKTRAN    | Deposit or withdraw money |
| BALINQ      | Check account balance     |

---

# Application Flow

```
User (CICS Screen)
       ↓
COBOL Transaction Program
       ↓
DB2 Database Update
       ↓
Batch Processing (JCL)
       ↓
Daily Banking Report
```

---

# Sample Output

```
ACCOUNT REPORT
--------------------------------
ACC NO    CUSTOMER NAME    BALANCE
100001    JOHN SMITH       12500.00
100002    ALICE BROWN      9800.00
100003    DAVID LEE        21500.00
```

---

# Skills Demonstrated

✔ COBOL programming
✔ DB2 SQL queries
✔ CICS transaction handling
✔ JCL batch job execution
✔ Enterprise banking logic
✔ Mainframe system design

---

# Industry Relevance

Technologies used in this project are widely used by large IT and banking companies such as:

* IBM
* Tata Consultancy Services
* Infosys
* Capgemini

These organizations maintain large **mainframe-based financial systems**.

---

# Future Improvements

Possible enhancements:

* VSAM file integration
* Loan processing module
* ATM transaction simulation
* REST API integration with COBOL
* Docker-based mainframe simulation environment

---

# License

This project is for **educational and portfolio purposes**.

---
