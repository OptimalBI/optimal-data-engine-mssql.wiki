ODE Satellites Record a Start and End Date for all rows.

### Start Dates:

New Rows, which have no Prior Version, use System Time as the Start Date.

New Versions of a Row use the End Date of the Prior Row as the Start Date.

### End Dates:

New Rows, which have no Prior Version, are given an End Date as specified as the "Global High Date" in the ODE Defaults Table.

As installed, this is<strong> 31 Dec 9999</strong>.

This Default can be customised during the Install process, after which it should never be altered.

Rows, which are End Dated due to a new Version being created, are given System Time as an End Date.

<strong>The Result Looks Like:</strong>

<table>
<tbody>
<tr>
<td>h_Customer_key</td><td>CustomerID</td><td>PersonID</td><td>TerritoryID</td><td>dv_row_start_date</td><td>dv_row_end_date</td></tr>
<tr>
<td>
799991</td><td>001</td><td>001</td><td>099</td><td>1 Mar 2015</td><td>31 Dec 9999</td></tr></tbody></table>

The above Customer was loaded into the Vault on the 1st of March 2015. As yet, the Customer has never been altered.

<table>
<tbody>
<tr>
<td>h_Customer_key</td><td>CustomerID</td><td>PersonID</td><td>TerritoryID</td><td>dv_row_start_date</td><td>dv_row_end_date</td></tr>
<tr>
<td>
217773</td><td>615</td><td>023</td><td>099</td><td>15 Jan 2015</td><td>7 Apr 2015</td></tr>
<tr><td>
217773</td><td>615</td><td>023 </td><td><strong>555</strong></td><td>7 Apr 2015</td><td> 31 Dec 9999</td></tr></tbody></table>

The above Customer was loaded into the Vault on the 15th January 2015.

On the 7th of April 2015, the Customer moved into a new Sales Territory and has remained ever since.
<table>
<tbody>
<tr>
<td>h_Customer_key</td><td>CustomerID</td><td>PersonID</td><td>TerritoryID</td><td>dv_row_start_date</td><td>dv_row_end_date</td></tr>
<tr>
<td>
644444</td><td>926 </td><td>683</td><td>021</td><td>7 Jan 2015</td><td>10 Jan 2015</td></tr>
<tr><td>
644444 </td><td>926</td><td>683</td><td> <strong>555</strong> </td><td>10 Jan 2015</td><td>20 Jan 2015</td></tr></tbody></table>

In this example, the Customer was loaded into the Vault on the 7th January 2015.

The Customer changed Territory on the 10th January 2015 and was Deleted (logically) from the Vault on the 20th of January 2015.

### Point in Time Queries:

In order to obtain a snapshot of a Satellite, at a desired Point in Time, the following typical SQL may be used:

```sql
SELECT [h_Customer_key]
,[CustomerID]
,[PersonID]
,[StoreID]
,[TerritoryID]
FROM [Demo_Vault].[sat].[s_Customer]
where '6 Apr 2015' >= [dv_rowstartdate]
and '6 Apr 2015' < [dv_rowenddate]
and [dv_is_tombstone] = 0
```

Returns:

<table>
<tbody>
<tr>
<td>h_Customer_key</td><td>CustomerID</td><td>PersonID</td><td>TerritoryID</td><td>dv_row_start_date</td><td>dv_row_end_date</td></tr>
<tr>
<td>
799991</td><td>001</td><td>001</td><td>099</td><td>1 Mar 2015</td><td>31 Dec 9999</td></tr>
<tr><td>
217773</td><td>615</td><td>023</td><td>099</td><td>15 Jan 2015</td><td>7 Apr 2015</td></tr></tbody></table>

For selecting the latest Version of Each Row in the Satellite, either:

```sql
SELECT [h_Customer_key]
,[CustomerID]
,[PersonID]
,[StoreID]
,[TerritoryID]
FROM [Demo_Vault].[sat].[s_Customer]
where [dv_row_is_current] = 1
and [dv_is_tombstone] = 0
```

or:

```sql
SELECT [h_Customer_key]
,[CustomerID]
,[PersonID]
,[StoreID]
,[TerritoryID]
FROM [Demo_Vault].[sat].[s_Customer]
where [dv_rowenddate] > '30 Dec 9999'
and [dv_is_tombstone] = 0
```

returns:
<table>
<tbody>
<tr>
<td>h_Customer_key</td><td>CustomerID</td><td>PersonID</td><td>TerritoryID</td><td>dv_row_start_date</td><td>dv_row_end_date</td></tr>
<tr>
<td>
799991</td><td>001</td><td>001</td><td>099 </td><td>1 Mar 2015</td><td>31 Dec 9999</td></tr>
<tr><td>
217773</td><td>615</td><td>023</td><td>555 </td><td>7 Apr 2015</td><td>31 Dec 9999</td></tr></tbody></table>

Also check <a href="https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Satellite-Change-Data-Capture-Functions">these Point-in-time satellite functions</a> you can create.