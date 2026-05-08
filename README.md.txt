1. What is Salesforce Platform?
Salesforce Platform is a cloud-based platform used to build business applications without managing servers or infrastructure.
It provides:


.Database storage


.Security and user management


.Automation tools


.Reports and dashboards


.Custom application development


.Companies use Salesforce for:


.Customer Relationship Management (CRM)


.Sales tracking


.Service management


.HR systems


.Inventory systems


.Custom enterprise apps


.The platform supports:


.Configuration (low-code/no-code)


Coding using:


	Apex (backend language)


	Lightning Web Components (frontend)	


	SOQL (query language)





2. Explain
A) App
An App in Salesforce is a collection of tabs, objects, and features grouped together for a specific business purpose.
Example:


Sales App


HR Management App


College Management App


An app helps users access related functionality from one place.
Example
A Library Management App may contain:


Books


Students


Issue Records


Reports



B) Object
An Object is like a database table that stores data.
Each object contains:


Records (rows)


Fields (columns)


Types of Objects


Standard Objects


Already provided by Salesforce


Example:


Account


Contact


Opportunity






Custom Objects


Created by users


Example:


Student


Employee


Course






Example
Student Object:


Name


Roll Number


Branch


Email



C) Tab
A Tab is used to access an object or feature in the Salesforce UI.
It acts like a menu item.
Example
If you create:


Student Object


Book Object


You can create:


Student Tab


Book Tab


Users click tabs to open records.

3. Difference: Configuration vs Coding
ConfigurationCodingLow-code / No-code approach Requires programming Done using clicks and setup menus Done using Apex, LWC, Visual force Faster development More flexible but complex Easy to maintain Requires developer knowledge Used for simple automation Used for advanced business logic Examples: Flow, Validation Rule, Workflow Examples: Apex Trigger, Apex Class
Example
Configuration


Create object


Add validation rule


Create Flow


Coding


Custom API integration


Complex calculations


Advanced automation using Apex



4. Your System Design (App + Objects + User Interaction)
Example: College Management System
App
College Management App

Objects
1. Student Object
Fields:


Student Name


Roll Number


Branch


Year


Phone Number


2. Faculty Object
Fields:


Faculty Name


Department


Subject


3. Course Object
Fields:


Course Name


Duration


Fee


4. Attendance Object
Fields:


Student


Date


Status



User Interaction Flow
Admin


Creates students and faculty


Assigns courses


Generates reports


Faculty


Marks attendance


Updates student performance


Student


Views attendance


Views course details



System Flow
User Login   ↓Open College Management App   ↓Access Tabs (Students / Courses / Attendance)   ↓Create or View Records   ↓Reports & Dashboards

Additional Features


Validation Rules → Prevent wrong data


Flow Automation → Send notifications


Reports → Attendance summary


Role Hierarchy → Different access for Admin, Faculty, Student