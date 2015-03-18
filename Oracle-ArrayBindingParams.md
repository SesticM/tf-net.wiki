# Introduction #

Here is how we went to averaging 400+ inserts per second using garden variety equipment and making it all easy.

This article continues to build on previous articles, especially, [Loading a .NET `DataSet` with `SDO\_GEOMETRY` from an AutoDesk DWG](http://code.google.com/p/tf-net/wiki/OracleDataSetFromDwg).

Since we have the dataset loaded with the geometry this illustrates one method of doing the table inserts. It took some desperation to come up with this and in fact I had actually coded-up doing the inserts from the dataset but I only got 8-10 inserts per seconds and with 1MM plus records to insert this would have taken days. I then coded-up SQLLoader scripts. No fun at all and SQLLoader  does not have what I would call a “smooth” interface when using `SDO_GEOMETRY`. Actually I read about “array bound inserts” on one of the Oracle OTN forums. Saved the day! ( or week if you will ).

# Details #

Please note that the only reference to actual table columns within these methods is the SQL statement itself. Not one cast!!! … Not one parameter data conversion!!!

Here is the statement that was used to build that dataset in [Loading a .NET `DataSet` with `SDO\_GEOMETRY` from an AutoDesk DWG](http://code.google.com/p/tf-net/wiki/OracleDataSetFromDwg).

```csharp
public string sqlselect = @"select ""ID"",""ALTKEY"",""VALIDFLG"",""NAME"",""FLOOR"",""SRCNAME"",""LAYER"",""AREASQFT"", ""PERIMETERFT"",""TXTCONTENTS"",""DATESTAMP"",""GEOMETRY"" from SOMECLEVERTABLENAME";
```

I note this, not because it is unusual but because this same exact statement is all that is used as the component to build the dataset and subsequent insert structures and objects.

First the helper method to instantiate the dataset. Nothing really remarkable here; just a generalized method to emit a dataset based upon a select statement.

```csharp
public static DataSet MaterializeDataSet(string _connectionString, string _sqlSelect, bool _returnProviderSpecificTypes, bool _includeSchema, bool _fillTable)
{
	DataSet ds = null;
	using(OracleConnection _oraconn = new OracleConnection(_connectionString))
	{
		try
		{
			_oraconn.Open();
			using(OracleCommand cmd = new OracleCommand(_sqlSelect, _oraconn))
			{
				cmd.CommandType = CommandType.Text;
				using(OracleDataAdapter da = new OracleDataAdapter(cmd))
				{
					da.ReturnProviderSpecificTypes = _returnProviderSpecificTypes;
					if (_includeSchema == true)
					{
						ds = new DataSet("SCHEMASUPPLIED");
						da.FillSchema(ds, SchemaType.Source);
						if (_fillTable == true)
						da.Fill(ds.Tables[0]);
					} else
					{
						ds = new DataSet("SCHEMANOTSUPPLIED");
						if (_fillTable == true)
						da.Fill(ds);
					}
					ds.Tables[0].TableName = "Table";
				} //using da
			} //using cmd
		} catch (OracleException _oraEx)
		{
			throw (_oraEx); // Actually rethrow
		} catch (System.Exception _sysEx)
		{
			throw (_sysEx); // Actually rethrow
		} finally
		{
			if (_oraconn.State == ConnectionState.Broken || _oraconn.State == ConnectionState.Open)
			_oraconn.Close();
		}
	} //using oraconn
	if (ds != null)
	{
		if (ds.Tables != null && ds.Tables[0] != null)
		return ds;
		else return null;
	} else return null;
}
```

After the loading of the dataset the insert structures and objects get dynamically built based upon the same SQL statement used to instantiate the dataset. For me the magic is the `GetInsertCommand()` from `OracleCommandBuilder` and then, of course, building a 2 dimensional `OBJECT` array to hold the ‘column’ BY ‘row’ values. Not one hard-coded field name! Obviously a very generalized method.

The ‘throttle”, if you will, is the parameter `_maxarraybindcount`. This value is used to dimension the ‘rows’ index of the array. Very important to say the least and it is some fun to play with.

```
public static DataSet MaterializeDataSet(string _connectionString, string _sqlSelect, bool _returnProviderSpecificTypes, bool _includeSchema, bool _fillTable)

{

	DataSet ds = null;

	using(OracleConnection _oraconn = new OracleConnection(_connectionString))

	{

		try

		{

			_oraconn.Open();

			using(OracleCommand cmd = new OracleCommand(_sqlSelect, _oraconn))

			{

				cmd.CommandType = CommandType.Text;

				using(OracleDataAdapter da = new OracleDataAdapter(cmd))

				{

					da.ReturnProviderSpecificTypes = _returnProviderSpecificTypes;

					if (_includeSchema == true)

					{

						ds = new DataSet("SCHEMASUPPLIED");

						da.FillSchema(ds, SchemaType.Source);

						if (_fillTable == true)

						da.Fill(ds.Tables[0]);

					} else

					{

						ds = new DataSet("SCHEMANOTSUPPLIED");

						if (_fillTable == true)

						da.Fill(ds);

					}

					ds.Tables[0].TableName = "Table";

				} //using da

			} //using cmd

		} catch (OracleException _oraEx)

		{

			throw (_oraEx); // Actually rethrow

		} catch (System.Exception _sysEx)

		{

			throw (_sysEx); // Actually rethrow

		} finally

		{

			if (_oraconn.State == ConnectionState.Broken || _oraconn.State == ConnectionState.Open)

			_oraconn.Close();

		}

	} //using oraconn

	if (ds != null)

	{

		if (ds.Tables != null && ds.Tables[0] != null)

		return ds;

		else return null;

	} else return null;

}
```


# Credits #

This wiki article was kindly contributed by Dennis Jonio.
