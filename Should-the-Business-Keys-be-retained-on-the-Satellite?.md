Since the Key is held on the Hub, why would you bother to keep the data on the Satellite as well?

Isn't this duplication?

In ODE, we would normally maintain the <a href="https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/Should-Business-Keys-be-Stored-as-Concatenated-Keys-or-Separate-Fields-in-the-Hub%3F">full, unconcatenated key</a> on the Hub.

Therefore, by definition, holding the same data on the satellite is redundant.

However, in practice, keeping the Source Key on the Satellite has a number of benefits.

Primarily, it enables traceability of the data. Tracking down data issues and fixing them becomes more reliable and simpler.

In addition, a query developer will often be able to jump directly from a link, to the required satellite, without joining to any Hub.  In this case, having a full set of data available is a benefit.

By default, ODE does not eliminate Key data from the Satellites.