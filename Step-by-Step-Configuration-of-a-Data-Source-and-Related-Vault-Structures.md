These concepts work in earlier versions of ODE only. They won’t work if you use the latest version. Refer [this page](https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Create-a-Data-Vault-with-ODE) for the latest version concepts.

In ODE terms, a Data Source can be either a Feed from an outside system or the result of a Stored Procedure, which has processed ODE Data into a new form.

In either case, the Configuration Involves 3 distinct Steps:

1. Configure the Vault
    * [Configure the Hubs](http://odeninja.wpengine.com/configure-a-new-hub/), generally to represent core business concepts;
    * [Links are configured](http://odeninja.wpengine.com/configure-a-new-link/) to define relationships between the Hubs
    * [Satellites](http://odeninja.wpengine.com/configure-a-new-satellite/) define where and how the actual data will be stored, in relation to either owning Hubs and Links.
1. [Configure the Data Source](http://odeninja.wpengine.com/configure-a-new-data-source/)
    * Each Source System is configured, mainly for Documentation / Lineage purposes.
    * Each “Source Table” references a Source System and may have logic attached to it in the form of a Stored Procedure.
    * All columns for the Source table need to be defined.
1. [Associate the Source Table to its Vault Structure](http://odeninja.wpengine.com/configure-the-hook-up-of-the-source-data-to-the-ode-vault-structures/).