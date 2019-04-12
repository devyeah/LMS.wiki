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

* objects (table): Pascal casing
* objects (view/function/stored procedure): Hungarian notation + Pascal casing, like vw_ThisIsSomeView, udf_GetSomeValue, usp_ProcessSomeData
* variable: camel casing
* parameter: Pascal casing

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


# HTML/CSS/JavaScript

> TBA