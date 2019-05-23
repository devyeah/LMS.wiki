# C#

## Naming Conventions

* Field / variable / parameter: camel casing
* Namespace / class / function / constant: Pascal casing

## Formatting

* 1 blank line in between functions

## No duplicate codes
* Refactor with reusables

## Exception Handling
* No exception suppressing
* No exception re-throwing without stack trace
* Log exception

## Magic values
* No magic numbers / strings
* Always use Enums & Constants

# T-SQL

## Naming Conventions

* Objects (table): Pascal casing
* Objects (view/function/stored procedure): Hungarian notation + Pascal casing, like vw_ThisIsSomeView, udf_GetSomeValue, usp_ProcessSomeData
* Objects (index): IX_TableName_KeyColumn1_KeyColumn2...
* Variable: camel casing
* Parameter: Pascal casing
* Avoid using reserved words, like User (use Account instead)
* No plural, should be all single except for functions / SP returning multiple records

## Formatting

* new line and indentation for each clause, e.g.:

```
SELECT Id, Name FROM dbo.Account
    WHERE Type = 2
```

## Data Type

* Choose the most appropriate data type, e.g.:
  * For more accurate date/time, use datetime2(7)
  * For security / distribution / migration, may choose uniqueidentifier over int/bigint
  * For handling / space usage, may use char(1) over nvarchar(n) if there is only 1 character

## Data Integrity
* Enforce foreign key constraints
* Enforce check constraints
* Primary key uses surrogate key (uniqueidentifier preferred)

## Columns
* Always specify all the columns that are required, either in SELECT or INSERT, DON'T USE *

## Index
* Proper covered index should be in place for specific biz logic
* Balance the number of specific indexes and general purpose indexes, it's double-edge sword


# HTML/CSS/JavaScript

> TBA