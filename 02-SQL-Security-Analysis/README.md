# SQL Security Analysis

## Project Overview

This project demonstrates my ability to use Structured Query Language (SQL) to investigate potential security issues, analyze login attempts, and retrieve employee information from a relational database.

This project was completed as part of the Google Cybersecurity Professional Certificate in a simulated training environment.

## Project Objectives

- Investigate suspicious login attempts.
- Identify failed login attempts outside normal working hours.
- Filter login activity by date and geographic location.
- Retrieve employee information by department.
- Apply SQL operators to support security investigations.
- Develop database analysis and analytical problem-solving skills.

## Tools and Technologies

- Structured Query Language (SQL)
- Relational Databases
- Database Filtering
- Security Log Analysis
- Authentication Monitoring

## Database Tables

| Table | Purpose |
| --- | --- |
| log_in_attempts | Contains records of user login activity |
| employees | Contains employee and departmental information |

## 1. Retrieve After-Hours Failed Login Attempts

To investigate potentially suspicious authentication activity, I filtered login records to identify unsuccessful login attempts occurring before 7:00 AM.

```sql
SELECT *
FROM log_in_attempts
WHERE login_status = 'failed'
AND login_time < '07:00:00';
```

### Query Breakdown

- SELECT * retrieves all columns.
- FROM identifies the database table.
- WHERE specifies the filtering conditions.
- AND requires both conditions to be true.

### Security Application

Failed login attempts outside normal working hours may warrant further investigation for unauthorized access or credential-based attacks.

## 2. Retrieve Login Attempts on Specific Dates

To investigate authentication activity associated with a particular date, I used the login_date field to filter records.

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = 'YYYY-MM-DD';
```

The date placeholder must be replaced with the actual date being investigated.

### Security Application

Date-based filtering helps security analysts narrow investigations to relevant incident periods and review associated authentication activity.

## 3. Retrieve Login Attempts Outside Mexico

To exclude login attempts originating from Mexico, I used the NOT LIKE operator with a wildcard.

```sql
SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';
```

### Query Breakdown

- NOT LIKE excludes records matching a specified pattern.
- MEX identifies the beginning of the country value.
- % represents zero or more additional characters.

### Security Application

Geographic filtering helps analysts identify login activity originating from unexpected locations. Geographic location alone does not establish malicious activity.

## 4. Retrieve Employees in Marketing

To identify employees belonging to the Marketing department, I used the following query:

```sql
SELECT *
FROM employees
WHERE department = 'Marketing';
```

### Security Application

Department-based filtering can help identify employees who may require targeted security updates, software installations, or access reviews.

## 5. Retrieve Employees in Finance or Sales

To retrieve employee records from two departments, I used the OR operator.

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
OR department = 'Sales';
```

### Query Breakdown

The OR operator retrieves records when at least one of the specified conditions is true.

### Security Application

This query can support security maintenance, departmental access reviews, and targeted system updates.

## 6. Retrieve Employees Outside the IT Department

To exclude employees belonging to the IT department, I used the inequality operator.

```sql
SELECT *
FROM employees
WHERE department != 'IT';
```

### Security Application

Excluding specific departments allows security teams to narrow the scope of investigations and maintenance activities.

## SQL Operators Demonstrated

| Operator | Function |
| --- | --- |
| SELECT | Retrieves data |
| FROM | Specifies the database table |
| WHERE | Filters records |
| AND | Requires both conditions to be true |
| OR | Requires at least one condition to be true |
| NOT LIKE | Excludes matching patterns |
| % | Wildcard character |
| = | Equal to |
| != | Not equal to |
| < | Less than |

## Security Principles Applied

- Authentication Monitoring
- Threat Detection Fundamentals
- Security Investigations
- Data Analysis
- Risk Identification
- Access Management

## Technical Skills Demonstrated

| Skill | Application |
| --- | --- |
| SQL | Writing structured database queries |
| Database Filtering | Retrieving relevant records |
| Security Analysis | Investigating suspicious authentication activity |
| Analytical Thinking | Identifying potentially relevant patterns |
| Technical Documentation | Explaining queries and their purpose |
| Incident Investigation | Narrowing the scope of security investigations |

## Key Takeaways

Through this project, I developed a stronger understanding of how SQL can support cybersecurity investigations and security operations.

I learned how to filter database records, combine multiple conditions, exclude irrelevant information, and retrieve data associated with potential security concerns.

These skills are applicable to security operations centers, information security, IT support, and incident response.

## Project Summary

This project demonstrates foundational SQL and database analysis skills through simulated cybersecurity investigations. Effective database filtering allows security professionals to isolate relevant information and make more informed investigative decisions.

---

Author: Derrick Akinyanju

Program: Google Cybersecurity Professional Certificate

Project Type: Hands-on Cybersecurity Training
