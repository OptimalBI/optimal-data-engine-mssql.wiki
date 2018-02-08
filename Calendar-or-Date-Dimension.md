Almost everything a data warehouse is asked to do involves dates: days, weeks, months, years, periods of interest, special days. These date details “are attached to virtually every fact table to allow [easy] navigation…” (<a href="http://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/calendar-date-dimension/">Source: Kimball Group</a>)

A date dimension consolidates these details in one place in your data warehouse, delivering these benefits:

* Every part of your warehouse understands dates and their attributes in the same way
* Common understanding reduces the burden on bespoke ETL code to calculate dates to satisfy reporting requirements
* Ability to traverse to any other grouping of dates, e.g. from months to quarters, or quarters to years

You can download ODE Calendar reference ensembles <a href="https://github.com/OptimalBI/optimal-data-engine-mssql-scripts/tree/master/ODE_Calendar">from here</a>. Follow the instruction to install Calendar to your ODE Data Vault and populate with the data. Code also includes New Zealand public holidays.