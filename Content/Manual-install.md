# Manual Install

For those unable to use NuGet through Visual Studio to install Glimpse, it can be setup manually. 

Manual installation involves two steps: building the binaries and updating `web.config`.

## Building Glimpse

Building Glimpse is quite simple:

1. Download the Glimpse source. [A `.zip` archive of the latest code from GitHub](https://github.com/Glimpse/Glimpse/archive/System.Web.Abstraction.zip) is available for convenience.
2. Extract the `.zip` file to a convenient location.
3. From a command prompt, browse to the root of the extracted files and execute the command `psake pack`.
4. In Windows Explorer, browse to `{extracted root}/builds/local`. A file named `Glimpse.zip` will be there containing all the assemblies required.

*Alternatively, Glimpse assemblies can be harvested from the corresponding Glimpse NuGet package with [NuGet Package Explorer](http://npe.codeplex.com/).*

5. Copy the Glimpse assemblies to the web applications libraries location, and add a project reference to them in Visual Studio.

## Configuring

Once references have been added, `web.config` must be modified for Glimpse to work.

Add the settings listed in the **Minimal Configuration** section on the [Configuration](Configuration) page to `web.config`.