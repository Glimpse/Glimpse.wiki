# ADO Integration

To retrieve data for the SQL tab, Glimpse attaches itself by providing its own [`GlimpseDbProviderFactory`](https://github.com/Glimpse/Glimpse/blob/master/source/Glimpse.Ado/AlternateType/GlimpseDbProviderFactory.cs) which wraps the standard ones.  This lets it collect information about how you're using your data connections.

If you're not using an ADO connection that uses the [`DbProviderFactories`](http://msdn.microsoft.com/en-us/library/system.data.common.dbproviderfactories.aspx) class, Glimpse won't collect any data for the SQL tab (out of the box).

You can fix this by manually providing a Glimpse-wrapped `IDbConnection`.

## Setting up Glimpse with your ADO connection

First, find the location where your connection or data context is created.  If you're using Linq to SQL, you'll find it in the `.designer.cs` file for your dbml.


    [global::System.Data.Linq.Mapping.DatabaseAttribute(Name="MyApp")]
    public partial class MyAppDataContext : System.Data.Linq.DataContext
    {
        private static System.Data.Linq.Mapping.MappingSource mappingSource = new AttributeMappingSource();
             
        #region Extensibility Method Definitions
             // snip
        #endregion
     
        public MyAppDataContext(string connection) : 
                base(connection, mappingSource)
        {
            OnCreated();
        }
     
        public MyAppDataContext(System.Data.IDbConnection connection) : 
                base(connection, mappingSource)
        {
            OnCreated();
        }
     
        // snip
    }

You can see two overloaded constructors, one of which takes an `IDbConnection`.  We want to use this constructor, passing in our `IDbConnection` wrapped in a [`GlimpseDbConnection`](https://github.com/Glimpse/Glimpse/blob/master/source/Glimpse.Ado/AlternateType/GlimpseDbConnection.cs).

For example, if you're using the overload with the connection string you need to change code like this:

    var context = new MyAppDataContext(myConnectionString);

to this:

    var context = new MyAppDataContext(
        new GlimpseDbConnection(
            new SqlConnection(myConnectionString)
        )
    );

All that's happening is that you're manually wrapping your connection in a `GlimpseDbConnection`. In short, if you have control over the creation of the `IDbConnection`, you can get Glimpse working with very little fuss. Of course, you'll need to include `Glimpse.Ado` in the project that calls this constructor.