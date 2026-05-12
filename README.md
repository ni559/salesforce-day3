# Salesforce Summer Program - Day 3

Today I learned about Objects, Fields, Records, Relationships, Formula Fields, and Validation Rules in Salesforce. I understood how Salesforce stores business data in a structured way.

## Difference Between App, Object, Record, and Field

### App
An App is a collection of tabs, objects, and tools used for a specific business process.

### Object
An Object stores data in Salesforce. It is similar to a table in a database.

### Record
A Record is a single row of data inside an object.

Example:
One student’s details in the Student object.

### Field
A Field stores individual information inside a record.

Examples:
- Student Name
- Email
- Age

## Standard vs Custom Objects

### Standard Objects
Objects already provided by Salesforce.

Examples:
- Account
- Contact
- Opportunity

### Custom Objects
Objects created based on business requirements.

Examples:
- Student
- Faculty
- Course
- Department

## College Management System Data Model

### Objects
- Student
- Faculty
- Course
- Department

### Relationships
- One department can have many courses
- One faculty member can teach many courses
- Many students can enroll in one course

### Lookup Relationships
- Student → Course
- Faculty → Department
- Course → Department

## Formula Fields

### Full Name
Combines first name and last name automatically.

Why?
It saves time and reduces manual work.

### Remaining Seats
Automatically calculates available seats in a course.

Why?
Users can quickly know seat availability.

### Percentage
Calculates student percentage automatically.

Why?
Automatic calculations reduce mistakes.

## Validation Rules

### Email Cannot Be Empty
Prevents saving records without an email address.

Why?
Every student should have proper contact information.

### Student Age Cannot Be Negative
Blocks invalid age values.

Why?
Negative age is impossible in real life.

### Course Seats Cannot Exceed Limit
Prevents entering more students than allowed.

Why?
Maintains proper course capacity.

## Why Structured Data is Important

Companies cannot manage everything using random Excel sheets because data becomes difficult to maintain, update, and track.

Structured data helps companies:
- Organize information properly
- Avoid duplicate records
- Maintain accurate data
- Build relationships between records
- Generate reports easily

## What I Understood Today

Today I learned how enterprise systems store data using objects and relationships. I also understood why formula fields and validation rules are important for maintaining accurate business data.
