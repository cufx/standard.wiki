**# Process to build generated files.**

1. Load CUFX SVN Libraries (this step is detailed of assembla /SVN set up)
1. Refresh CVN repository files and generator tool
* MS Visual studio (as example) – Update solution to latest version
* MS Visual studio (as example) – Clean & rebuild Generator Solution
3. Navigate to tool path : C:\{user defined from installation}\cufx-working-groups\trunk\CUFX\Generator\bin\Debug
1. Execute CUFX.Generator.exe 
1. Resolve log errors if present; rerun until 
1. Under the current file path enter sub directory GeneratedFiles;  there are 4 sub directories of generated results. 
* HTML – contains all the HTML files for each XSD definition
* JSON - contains the JSON examples for each XSD definition, replicates 5 occurrences of nested structures. 
* WCF – contains the CUFX.cs file for the combined result of all XSD files. 
* XML – contains the XML structures for each XSD definition
7. Execute ‘Process to build HTML Index file’.  Process builds the HTML index for the HTML directory. 

