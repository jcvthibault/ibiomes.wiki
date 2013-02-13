<h2>Data publication</h2>
<ul>
<li>Copy and register a directory into iBIOMES</li>
<li>Register a directory into iBIOMES (in-place registration)</li>
<li>Parse a directory to extract metadata (no registration)</li>
</ul>
<h3>Copy and register an experiment into iBIOMES</h3>
<p>Use the <i>push</i> command to physically copy a local directory and its content to a remote iBIOMES server.</p>
<pre>ibiomes push -i local-dir [-o irods-vpath] [-s software] [-x xml-descriptor] [-r default-resc]

[-i local-dir] Path to the local directory to parse/register
[-o irods-vpath] Virtual path to the iRODS collection to be created
[-s software] Name of the software package used to run the simulation/calculations (e.g. amber, nwchem)
[-x xml-descriptor] Path to the XML descriptor that specifies metadata generation rules
[-r default-resc] Name of the default iRODS resource to use for storage.</pre>

<h3>Register an experiment into iBIOMES (in-place registration)</h3>
<p>Use the <i>register</i> command to register a local directory and its content into iBIOMES. 
This assumes that the input directory is hosted by a machine that is already integrated into an iBIOMES zone.</p>
<pre>ibiomes register -i local-dir [-o irods-vpath] [-s software] [-x xml-descriptor]

[-i local-dir] Path to the local directory to register
[-o irods-vpath] Virtual path to the iRODS collection to be created
[-s software] Name of the software package used to run the simulation/calculations (e.g. amber, nwchem)
[-x xml-descriptor] Path to the XML descriptor that specifies metadata generation rules</pre>
	
<h3>Parse a directory to extract metadata (no registration)</h3>
<p>Use the <i>parse</i> command to generate a list of metadata based on the input directory and its content.
You can use this command to test the metadata extraction process before actually registering your experiments into iBIOMES using <i>push</i> or <i>register</i></p>
<p>This command is also useful to create XML descriptors or static HTML pages for your experiments. This is done by specifying the output format (-f) and the output file path (-o)</p>
<pre>ibiomes parse -i local-dir [-s software] [-x xml-descriptor] [-f format] [-o output-file] [--verbose]

[-i local-dir] Path to the local directory to parse
[-s software] Name of the software package used to run the simulation/calculations (e.g. amber, nwchem)
[-x xml-descriptor] Path to the XML descriptor that specifies metadata generation rules
[-f format] Format of the ouput. Possible values: 'html', 'xml' (default is 'text')
[-o output-file] Path to the output file when parsing a directory.
[--verbose] Display file metadata. By default only the experiment-level metadata will be displayed. </pre>
