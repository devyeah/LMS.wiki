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



# HTML/CSS/JavaScript

> TBA