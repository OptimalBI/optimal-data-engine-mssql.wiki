# Data Vault with ODE
Data Vault is a Data Warehousing methodology. Learn more about it [here](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Data-Vault). ODE is a config-driven engine for building and managing Data Vaults.

At the moment ODE only works with MS SQL Server. Refer [here](https://github.com/OptimalBI/optimal-data-engine-mssql) for the latest ODE installation.

# Modelling a Data Vault with ODE
Refer [our approach](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Big-List-of-Standards) for ODE Data Vault structure. This article describes ODE DV objects naming convention you can follow.

# Configuring with ODE
Make sure you are running the latest version of ODE. [This article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/What-Is-My-Current-ODE-Version%3F) helps if you have ODE installed, but you don’t know its version. If your version is ODE v2 or v4, some of the following articles are irrelevant to you. Either [upgrade](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Upgrade-ODE) to the latest version or use scripts that match your version: [ODE v2 scripts](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Building-a-Data-Vault-with-ODE-v2), [ODE v4 scripts](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Building-a-Data-Vault-with-ODE-v4).

[These steps](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Create-a-Data-Vault-with-ODE) will help you with creating the databases for data vault.

Follow [these steps](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Preparation-for-Data-Vault-Modeling) to configure new data source. Once this is done, you can create as many ensembles as you want using the same source database. Use [this article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-a-Hub-and-Satellite-Quickly-and-Efficiently) to configure a Hub and Satellite. Then use [this article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-a-Link-and-Satellite-Quickly-and-Efficiently) to configure a Link.

Refer a [quick start](http://ode.ninja/quick-start-with-ode-v4/) to build your first Data Vault ensemble based on the Adventure Works table in a few minutes.

# Managing the Data Vault with ODE
Once Data Vault is configured, [build physical tables](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-Missing-Vault-Objects).

ODE engine allows [scheduling the data loads](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Task-Scheduling) and [releasing configuration](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Configuration-Release-Management) to another environment.

[Query builder](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Query-Builder) could help with selecting the data from Data Vault.

Once your Data Vault is up and running, use [this article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Monitor-and-Troubleshoot-Data-Loads) to monitor data loads and troubleshoot exceptions.

# Other Cool Features
Use [Metrics Vault](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Metrics-Vault) to audit and capture all the pretty data about your Data Vaults.

Any two Data Vault objects could be [reconciled against each other](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Reconcile-Tables-Using-ODE-v4), just let ODE know how to match fields from both sides.

ODE supports data loads from another data source server via SQL Server Integration Services. [This article describes](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/SSIS-Packages-Data-Load-Type) how to generate SSIS packages with BIML scripts. This functionality could be used for [quick semi-automated Persistent Stage Area](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Persistent-Staging-Area-with-ODE) generation.

SSIS package load supports MS SQL Server Change data capture. We have also enabled CDC within the ODE, [read here about ODE CDC](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Satellite-Change-Data-Capture-Functions). [This article](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-CDC-Load-for-Business-Satellite) provides you with an example of how ODE CDC could help.

Every Data Warehouse has Calendar, also known as Date Dimension. You can download ODE <a href="https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Calendar-or-Date-Dimension">default calendar from here</a>.

# Frequently Asked Questions
Got stuck? Maybe one of the following articles could help.

### ODE Config Structure

[ODE Config Entity Relationship Diagram](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/ODE-Entity-Relationship-Diagram)

### Hubs
[Should Business Keys be Stored as Concatenated Keys or Separate Fields in the Hub?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Should-Business-Keys-be-Stored-as-Concatenated-Keys-or-Separate-Fields-in-the-Hub%3F)

### Links
[How To Implement a Link in ODE?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-a-Link-in-ODE%3F)<br />
[How To Implement Same-As or Hierarchical Link](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-Same-As-Link)<br />
[Where do you Store Point in Time for Information for a Link](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Where-do-you-Store-Point-in-Time-for-Information-for-a-Link)<br />
[Why do Queries, used to load Links often use DISTINCT?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-Queries,-used-to-load-Links-often-use-DISTINCT%3F)

### Satellites
[How To Create Calculated Fields](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Create-a-Calculated-Field)<br />
[How Does ODE Deal with Start / End Dating of Satellites](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-Does-ODE-Deal-with-Start---End-Dating-of-Satellites)<br />
[Should the Business Keys be retained on the Satellite?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Should-the-Business-Keys-be-retained-on-the-Satellite%3F)<br />
[What are Tombstone Rows and why does ODE have them?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/What-are-Tombstone-Rows-and-why-does-ODE-have-them%3F)<br />
[Why do we use specify a Unique Row Key on Satellite Tables?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-we-use-specify-a-Unique-Row-Key-on-Satellite-Tables%3F)<br />
[Why do we Record the Source of each Row in a Satellite?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-we-Record-the-Source-of-each-Row-in-a-Satellite%3F)<br />
[Why do we Capture all Column Detail in the Configuration Database?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Why-do-we-Capture-all-Column-Detail-in-the-Configuration-Database%3F)

### Delta load
[How To Implement Delta Load](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Implement-CDC-Load-for-Business-Satellite)

### Release
[How To Do a Full Release](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Do-a-Full-Release)<br />
[How To Do an Incremental Release](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Do-an-Incremental-Release)<br />
[How To Back Out a Release?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Back-Out-a-Release%3F)<br />
[How to Release Often without much trouble](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Release-Config-with-SSIS-package)

### Business rules
[How To Version Business Rules](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Version-Business-Rules)

### Physical tables
[How to Create Missing Vault Objects](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-to-Create-Missing-Vault-Objects)

### Administration
[How To Monitor and Troubleshoot Data Loads?](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Monitor-and-Troubleshoot-Data-Loads)