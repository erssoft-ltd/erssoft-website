---
title: "Having Data Is Not the Same as Having Information"
description: "A practical ERP approach to turning production data into useful information through dynamic queries, user-defined columns and reusable templates."
category: "Business Intelligence"
author: "ErsSoft Limited"
date: 2026-12-13
---

![Turning ERP data into useful information through user-driven dynamic query screens.](/images/insights/having-data-is-not-the-same-as-having-information.webp)


## 1. The Value of ERP Data

Businesses create large amounts of data through their ERP systems every day.

Data from purchasing, stock management, production, quality control, sales and finance is stored in these systems.

However, having a large amount of data does not mean that users can easily access the information they need.

The important thing is to access the right information at the right time and in the right format.

**Data is a resource. Creating value from this resource depends on how we use it.**

## 2. Manual Work from ERP to Excel

ERP systems provide different query screens to help users access data.

However, not all the information on these screens is always useful for every user.

During my professional experience in spool fabrication, I noticed that users exported all the columns from existing ERP screens to Excel and then worked on the data again.

They removed unnecessary columns, filtered the data and organised it according to their needs.

When they needed similar information again, they repeated the same tasks.

This raised a simple question:

**Why could users not prepare the information they needed directly from the ERP system?**

## 3. A User-Driven Dynamic Query Screen

To meet this need, I developed a dynamic query application using ERP data.

The main purpose was to allow users to decide which data they wanted to search and which information they wanted to see.

Users could add different query methods to their search criteria and select the columns they wanted to display.

They could also paste their own list of spools directly into a spool pool and search for all these spools together.

This allowed users to define the information they needed before running the query.

## 4. Searching Across All Production Stages

The application allowed users to search across all stages of spool fabrication.

Based on their search criteria, users could view information such as:

- Spool number
- Last completed work centre
- Pending work centres
- Other spool information selected by the user

Data from different production stages could be displayed on the same screen.

This helped users understand the current production status based on their own information needs.

## 5. Dynamic SQL Queries

The application used dynamic SQL queries to collect the required information from the ERP database.

The process worked as follows:

1. The user defined the search criteria.
2. If needed, the user pasted a spool list into the spool pool.
3. The user selected the columns to display.
4. The application automatically created the SQL query based on these selections.
5. The results were prepared in the format defined by the user.
6. The user could view the results on the screen or export them to an Excel file.

Users did not need to understand SQL or the database structure.

They decided what information they needed, and the application managed the technical work.

## 6. Making Excel More Efficient

The purpose of this application was not to replace Excel.

The aim was to reduce the manual work that users repeatedly performed after exporting ERP data to Excel.

Users could select the information and columns they needed before running the query.

They could then view the results on the screen or export them directly to Excel in the required format.

This reduced the time spent preparing data while allowing users to continue working with Excel when needed.

## 7. User-Defined Query Templates

Users often needed to run the same queries regularly.

For this reason, I added a feature that allowed users to save their query settings as templates.

Users could save their search criteria and column selections for future use.

They could then select one of their saved templates and run the same type of query again.

There was no need to define the same search criteria and columns every time.

Each user could build their own library of query templates based on their business needs.

## 8. Previous and New Working Methods

| Previous Method | New Method |
|---|---|
| Exporting all columns from existing screens | Selecting only the required columns |
| Exporting data to Excel | Viewing results on the screen or exporting to Excel |
| Filtering data manually in Excel | Defining search criteria before running the query |
| Reorganising data in Excel | Preparing data in the required format |
| Repeating similar manual tasks | Reusing saved query templates |

We did not change the existing ERP data.

We improved the way users accessed and used that data.

## 9. Self-Service Business Intelligence

Production and planning specialists should not need to understand database structures or write SQL queries.

Users should focus on their business processes and information needs.

Technology should manage the technical work required to prepare that information.

This approach follows the basic principles of Self-Service Business Intelligence (Self-Service BI).

Allowing users to create their own queries, select the information they need and reuse saved templates can help businesses:

- Access information more quickly.
- Understand the current production status.
- Identify pending production activities.
- Review production priorities.
- Reduce repetitive manual work.
- Support better business decisions.

## 10. Conclusion

ERP systems are an important source of business data.

However, accessing data and accessing useful information are not the same thing.

When users need to repeatedly reorganise ERP data in other applications, they spend valuable time and effort.

The main purpose of this application was to help users prepare the information they needed directly and reuse their query settings.

The purpose of technology is not only to collect and store data. It should also help people access information, use their time more efficiently and make better decisions.

**The real value of ERP data is not in storing it, but in turning it into useful information for better business decisions.**

---

**ErsSoft Limited | United Kingdom**

ERP Consulting • Business Intelligence • Data & Analytics

*Creating Value Through Technology.*
