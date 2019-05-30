**# Process to build generated files.**

1. Load CUFX SVN Libraries (this step is detailed of assembla /SVN set up)
2. Refresh CVN repository files and generator tool
3. MS Visual studio (as example) – Update solution to latest version
1.   b.MS Visual studio (as example) – Clean & rebuild Generator Solution
1. 3.Navigate to tool path : C:\{user defined from installation}\cufx-working-groups\trunk\CUFX\Generator\bin\Debug
1. 4.Execute CUFX.Generator.exe 
1.   a.Resolve log errors if present; rerun until 
1. 5.Under the current file path enter sub directory GeneratedFiles;  there are 4 sub directories of generated results. 
1.   a.HTML – contains all the HTML files for each XSD definition
1.   b.JSON - contains the JSON examples for each XSD definition, replicates 5 occurrences of nested structures. 
1.   c.WCF – contains the CUFX.cs file for the combined result of all XSD files. 
1.   d.XML – contains the XML structures for each XSD definition
1. 6.Execute ‘Process to build HTML Index file’.  Process builds the HTML index for the HTML directory. 

