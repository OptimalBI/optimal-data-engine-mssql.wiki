The following is a sample script, which will do all the necessary work to create a Hub and Satellite combination with minimal effort and fiddling with Configuration.

In addition, the script can be set to add a Satellite to an existing Hub.

Modify this script as required to suit the standards of your installation.

The script requires a Stage Table to exist, which it uses to obtain the necessary metadata for creating all Configuration details.

It expects a Schedule and a suitable Source System to exist in your Configuration (there are example snippets for creating these in the script). This script will add source table to the schedule. If the source table has dependencies on other Data Vault tables to be executed first, hierarchy should be [added manually](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Task-Scheduling).

Further, it will create a Release for the Satellite (and if there is one, the Hub), to simplify releasing the newly created Configuration to Test / Production.

Script outputs every step of the execution. It includes hub and satellite keys, list of columns, schedule record etc. These may be required in case of further modifications to configured objects. Otherwise most of the output could be ignored.

Note that the script will create all the necessary Configuration, but it doesn’t create the Hub and Satellite table(s) in the Vault.

* The last part of the script produces a set of useful scripts which can be used to:
* Create the Tables in the Data Vault
* Populate the tables by manual one-off load
* Select from the tables to check that they have been created and populated as expected.

The script can be found at:

[Create_Hub_and_Satellite.sql](https://github.com/OptimalBI/optimal-data-engine-mssql-scripts/blob/cf0e839f70d20fffd3dd1a7583f045cbd7aa60a8/ode_to_mssql_scripts/Configuration/Create_Hub_and_Satellite.sql)

You may also want to check articles about [retaining the business key](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Should-the-Business-Keys-be-retained-on-the-Satellite%3F) on the satellite, [creating calculated fields](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Create-a-Calculated-Field) and [how to version business rules](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Create-a-Calculated-Field).