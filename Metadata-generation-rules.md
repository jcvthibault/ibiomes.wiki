This page describes the structure of the XML file that you can use to customize the way metadata is generated when parsing a file for publication in iBIOMES.

<h3>Schema overview</h3>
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

<h3>Examples</h3>
<pre>
&lt;rules&gt;
   &lt;rule type=&quot;experiment&quot;&gt;
       &lt;metadata&gt;
          &lt;avu attribute=&quot;force_field&quot;&gt;SPC/E&lt;/avu&gt;
       &lt;/metadata&gt;
  &lt;/rule&gt;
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