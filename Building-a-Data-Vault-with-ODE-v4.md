# Data Vault with ODE
Data Vault is a Data Warehousing methodology. Learn more about it [here](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Data-Vault). ODE is a config-driven engine for building and managing Data Vaults.

At the moment ODE only works with MS SQL Server. Refer [here](https://github.com/OptimalBI/optimal-data-engine-mssql) for the latest ODE installation.

# Modelling a Data Vault with ODE
Refer [our approach](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Big-List-of-Standards) for ODE Data Vault structure. [This article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Data-Vault-naming-standards) describes ODE DV objects naming convention you can follow.

# Configuring with ODE
Make sure you are running the latest version of ODE. [This article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/What-Is-My-Current-ODE-Version%3F) helps if you have ODE installed, but you don’t know its version. If your version is ODE v2, some of the following articles are irrelevant to you. Either [upgrade](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Upgrade-ODE) to the latest version or use [ODE v2](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Building-a-Data-Vault-with-ODE-v2) scripts.

Refer a [quick start](http://ode.ninja/quick-start-with-ode-v4/) to build your first Data Vault ensemble based on Adventure Works table in a few minutes.

Ready to start with the real data? Use [this article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-a-Hub-and-Satellite-Quickly-and-Efficiently-with-ODE-v4) to configure a Hub and Satellite. Then use [this article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-a-Link-and-Satellite-Quickly-and-Efficiently) to configure a Link.

# Managing the Data Vault with ODE
Once Data Vault is configured, [build physical tables](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-Missing-Vault-Objects).

ODE engine allows [scheduling the data loads](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Task-Scheduling) and [releasing configuration](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Configuration-Release-Management) to another environment.

[Query builder](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Query-Builder) could help with selecting the data from Data Vault.

# Other Cool Features
Use [Metrics Vault](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Metrics-Vault) to audit and capture all the pretty data about your Data Vaults.

Any two Data Vault objects could be [reconciled against each other](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-a-Hub-and-Satellite-Quickly-and-Efficiently-with-ODE-v4), just let ODE know how to match fields from both sides.

# Frequently Asked Questions
Got stuck? Maybe one of the following articles could help.

### ODE Config Structure

[ODE Config Entity Relationship Diagram](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/ODE-Entity-Relationship-Diagram)

### Hubs

[Should Business Keys be Stored as Concatenated Keys or Separate Fields in the Hub?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Should-Business-Keys-be-Stored-as-Concatenated-Keys-or-Separate-Fields-in-the-Hub%3F)

### Links

[How To Implement a Link in ODE?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-a-Link-in-ODE%3F)

[How To Implement Same-As or Hierarchical Link](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-Same-As-Link)

[Where do you Store Point in Time for Information for a Link](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Where-do-you-Store-Point-in-Time-for-Information-for-a-Link)

[Why do Queries, used to load Links often use DISTINCT?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-Queries,-used-to-load-Links-often-use-DISTINCT%3F)

### Satellites

[How To Create Calculated Fields](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Create-a-Calculated-Field)

[How Does ODE Deal with Start / End Dating of Satellites](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-Does-ODE-Deal-with-Start---End-Dating-of-Satellites)

[Should the Business Keys be retained on the Satellite?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Should-the-Business-Keys-be-retained-on-the-Satellite%3F)

[What are Tombstone Rows and why does ODE have them?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/What-are-Tombstone-Rows-and-why-does-ODE-have-them%3F)

[Why do we use specify a Unique Row Key on Satellite Tables?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-we-use-specify-a-Unique-Row-Key-on-Satellite-Tables%3F)

[Why do we Record the Source of each Row in a Satellite?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-we-Record-the-Source-of-each-Row-in-a-Satellite%3F)

[Why do we Capture all Column Detail in the Configuration Database?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-we-Record-the-Source-of-each-Row-in-a-Satellite%3F)

### Delta load

[How To Implement Delta Load](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-Delta-Load-in-ODE-v4)

### Release

[How To Do a Full Release](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Do-a-Full-Release)

[How To Do an Incremental Release](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Do-an-Incremental-Release)

[How To Back Out a Release?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Back-Out-a-Release%3F)

### Business rules

[How To Version Business Rules](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Version-Business-Rules)

### Physical tables

[How to Create Missing Vault Objects](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-Missing-Vault-Objects)