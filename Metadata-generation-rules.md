This page describes the structure of the XML file that you can use to customize the way metadata is generated when parsing a file for publication in iBIOMES.

<h2>Schema</h2>
<h3>Overview</h3>
The XML defines a set of rules through the following schema:
<pre>
&lt;rules&gt;
   &lt;rule type=&quot;[experiment|directory|file]&quot; match=&quot;PATTERN&quot;&gt;
       &lt;metadata&gt;
          &lt;avu attribute=&quot;ATTRIBUTE_CODE&quot;&gt;VALUE&lt;/avu&gt;
       &lt;/metadata&gt;
  &lt;/rule&gt;
&lt;/rules&gt;
</pre>
Each rule can apply to the experiment level, a (sub)directory, or a file. For directory and file rules, the targets are matched using file path matching pattern. <br/>
<pre>
Special characters:
* matches any sequence of characters
$ matches any single character
| OR operator
</pre>
For example *.(prmtop|topo|top) would match any file with the extension .prmtop, .topo, or .top.
<h3>File rules</h3>
File rules follow the general schema, but allow the specification of a file format and a class.
<pre>
&lt;rules&gt;
   &lt;rule type=&quot;file&quot; match=&quot;PATTERN&quot; format=&quot;FILE_FORMAT&quot; class=&quot;[analysis|structure|topology|parameters]&quot;&gt;
       &lt;metadata&gt;
          &lt;avu attribute=&quot;ATTRIBUTE_CODE&quot;&gt;VALUE&lt;/avu&gt;
       &lt;/metadata&gt;
  &lt;/rule&gt;
&lt;/rules&gt;
</pre>

<ul>
<li><strong>analysis:</strong> Flag the file as analysis data. In the web portal these files will be presented as such in the experiment summary page.</li>
<li><strong>structure:</strong> Use this for a Jmol supported file that should be displayed in the experiment summary page in the web portal</li>
<li><strong>topology:</strong> Use this flag if the file should be used as the source of topology/structure-related metadata for the experiment.</li>
<li><strong>parameters:</strong> Use this flag if the file should be used as the source of method/parameter-related metadata for the experiment.</li>
</ul>

<h2>Examples</h2>
<h3>Experiment-level rules</h3>
<pre>
&lt;rules&gt;
   &lt;rule type=&quot;experiment&quot;&gt;
       &lt;metadata&gt;
          &lt;avu attribute=&quot;force_field&quot;&gt;SPC/E&lt;/avu&gt;
       &lt;/metadata&gt;
  &lt;/rule&gt;
&lt;/rules&gt;
</pre>

<h3>File-level rules</h3>
The first 2 rules are used to define the format of files based on their extension. The third rule assigns metadata to a CSV file that follows a certain naming convention.
<pre>
&lt;rules&gt;
  &lt;rule type=&quot;file&quot; match=&quot;*.(prmtop|topo|top|parm|parm7)&quot; format=&quot;AMBER parmtop&quot;&gt;
  	&lt;metadata&gt;&lt;/metadata&gt;
  &lt;/rule&gt;
  &lt;rule type=&quot;file&quot; match=&quot;*.com&quot; format=&quot;GAUSSIAN com&quot;&gt;
  	&lt;metadata&gt;
	    &lt;avu attribute=&quot;software_name&quot;&gt;Gaussian&lt;/avu&gt;
  	&lt;/metadata&gt;
  &lt;/rule&gt;
  &lt;rule type=&quot;file&quot; match=&quot;summary.ETOT(.csv)?&quot; format=&quot;CSV&quot; class=&quot;analysis&quot;&gt;
    &lt;metadata&gt;
      &lt;avu attribute=&quot;file_description&quot;&gt;Evolution of total energy over time&lt;/avu&gt;
      &lt;avu attribute=&quot;data_labels&quot;&gt;Time,Etot&lt;/avu&gt;
      &lt;avu attribute=&quot;data_units&quot;&gt;ps,KCal/mol&lt;/avu&gt;
    &lt;/metadata&gt;
  &lt;/rule&gt;
&lt;/rules&gt;
</pre>
<p>Define all images as analysis data to be presented in the experiment summary:</p>
<pre>
&lt;rule type=&quot;file&quot; match=&quot;*.(png|jpg|jpeg|gif|tif)&quot; class=&quot;analysis&quot;&gt;
  &lt;metadata&gt;&lt;/metadata&gt;
&lt;/rule&gt;
</pre>

