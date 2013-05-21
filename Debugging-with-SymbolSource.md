## Debugging with SymbolSource ##

SymbolSource is a service which exposes PDB symbols so you can step through Glimpse code while debugging your application. There are a few things to configure before we can begin, see [symbolsource.org](http://www.symbolsource.org/Public/Home/VisualStudio) for more information.

Within Visual Studio:
1. Go to Tools -> Options -> Debugger -> General
1. Uncheck “Enable Just My Code (Managed only)”
1. Uncheck “Enable .NET Framework source stepping”
1. Check “Enable source server support”
1. Uncheck “Require source files to exactly match the original version”
1. Go to Tools -> Options -> Debugger -> Symbols
1. Select a folder for the local symbol/source cache
1. Add symbol servers under “Symbol file (.pdb) locations”
  * http://referencesource.microsoft.com/symbols
  * http://srv.symbolsource.org/pdb/Public
  * http://srv.symbolsource.org/pdb/MyGet
  * http://msdl.microsoft.com/download/symbols
1. To speed up startup of the debug session, you can specify only the Glimpse dlls to be loaded. Go to Tools -> Options -> Debugger -> Symbols, select "Only specified modules" and enter `Glimpse.*.dll`

Now you can step into Glimpse code while debugging.