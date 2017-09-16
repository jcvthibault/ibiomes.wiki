<h2>Prerequisites</h2>
<ul>
<li><a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Java Development Kit (JDK) 1.7+</a></li>
<li><a href="http://maven.apache.org/">Maven</a></li>
</ul>
<h2>Building with Maven</h2>
<h3>Maven</h3>
<p>iBIOMES uses <a href="http://maven.apache.org/">Maven</a> for dependency management. See the pom.xml files for references to dependencies.</p>
<h3>Building everything</h3>
<code>cd ./ibiomes</code><br/>
<code>mvn clean package</code>
<h3>Building a particular module</h3>
<p>The code is broken down into multiple modules:</p>
<ul>
<li><strong>ibiomes-parsers:</strong> file/experiment parsers</li>
<li><strong>ibiomes-catalog:</strong> metadata catalog for data description and indexing.</li>
<li><strong>ibiomes-graphics:</strong> tools to manipulate images and generate plots.</li>
<li><strong>ibiomes-lite:</strong> iBIOMES Lite project. Requires the <strong><i>ibiomes-grid</i></strong> and <strong><i>ibiomes-graphics</i></strong> modules.</li>
<li><strong>ibiomes-grid:</strong> interface with iRODS (data publication, search, etc). Requires the <strong><i>ibiomes-parsers</i></strong> module.</li>
<li><strong>ibiomes-web:</strong> iBIOMES web portal. Requires the <strong><i>ibiomes-grid</i></strong> and <strong><i>ibiomes-graphics</i></strong> modules.</li>
<li><strong>ibiomes-ws:</strong> REST interface for the metadata catalog. Requires the <strong><i>ibiomes-parsers</i></strong> module.</li>
</ul>
<p>To build a particular module, <i>cd</i> to the corresponding directory then type:</p>
<code>mvn clean package</code>