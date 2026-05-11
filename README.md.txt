Salesforce Summer Program – Day 3
1. Difference Between App, Object, Record and Field
App
Collection of related objects and tabs
Used for a specific business purpose
Helps users access required features easily
Makes navigation simple in Salesforce

Example:
College Management App

Object
Stores a particular type of information
Similar to a database table
Contains records and fields
Helps organize data properly

Examples:

Student
Faculty
Course
Department
Record
A single entry inside an object
Stores complete details of one item
Similar to a row in a table

Example:
Rahul’s student details form one record.

Field
Stores individual pieces of information
Similar to columns in a table
Defines what type of data is stored

Examples:

Name
Age
Email
Phone Number
Course Name
2. Standard vs Custom Objects
Standard Objects
Already provided by Salesforce
Used for common business activities
No need to create manually
Comes with built-in features

Examples:

Account
Contact
Lead
Opportunity
Custom Objects
Created according to business needs
Helps build organization-specific applications
Fully customizable
Used in real-time projects

Examples:

Student
Faculty
Department
Course
3. College Management System
Objects Used
Student
Faculty
Course
Department
Relationships
Department → Faculty
One department can contain many faculty members
Helps manage faculty under departments
Department → Course
One department can manage multiple courses
Organizes courses department-wise
Course → Student
One course can contain many students
Helps track enrolled students
Faculty → Course
One faculty member can teach many courses
Makes course allocation easier
Relationship Type

Lookup Relationship

Why Lookup?
Easy to manage
Flexible relationship
Objects can work independently
Commonly used in Salesforce
Data Model Diagram
Department
   │
   ├── Faculty
   │
   └── Course
           │
           └── Student
4. Formula Fields
Full Name
Combines first name and last name automatically
Reduces manual typing
Saves time
Improves consistency
Remaining Seats

Formula:
Total Seats - Enrolled Students

Displays available seats automatically
Helps avoid overbooking
Gives real-time information
Percentage
Calculates marks percentage automatically
Reduces human errors
Makes result calculation easier
5. Validation Rules
Email Cannot Be Empty
Prevents saving records without email
Ensures proper contact details
Improves communication
Student Age Cannot Be Negative
Blocks invalid age values
Maintains accurate student records
Improves data quality
Course Seats Limit
Prevents students exceeding course capacity
Helps manage admissions properly
Avoids confusion during enrollment
6. Reflection – Why Structured Data is Important
Problems with Random Spreadsheets
Duplicate data
Missing information
Difficult reporting
Data inconsistency
Security issues
Hard to manage large data
Benefits of Structured Data in Salesforce
Organized information
Better relationships between data
Easy reporting
Automation support
Improved decision making
Reduced manual work
Better security
Scalable for large companies
Reflective Questions
1. Why can’t companies manage everything using Excel sheets?
Difficult to manage large data
Higher chance of errors
Hard to maintain relationships
Poor security and reporting
2. Why are relationships important between objects?
Connect related information
Improve data organization
Help generate better reports
Reduce duplicate data
3. What problems happen if data is inconsistent?
Wrong reports
Duplicate records
Business confusion
Poor decisions
4. Why should repetitive calculations be automated?
Saves time
Reduces mistakes
Improves efficiency
Provides accurate results
5. Why should invalid data be blocked early?
Maintains clean data
Avoids future problems
Improves reliability
6. Why is Salesforce called a metadata-driven platform?
Most development happens through configuration
Uses objects, fields, and rules
Less coding required
Faster application development