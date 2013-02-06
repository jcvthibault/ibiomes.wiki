<h2>Prerequisites</h2>
<ul>
<li><a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Java Development Kit (JDK) 1.7+</a></li>
<li><a href="http://maven.apache.org/">Maven</a></li>
</ul>
<h2>Building with Maven</h2>
<h3>Maven</h3>
<p>iBIOMES uses <a href="http://maven.apache.org/">Maven</a> for dependency management. See the pom.xml files for references to dependencies.</p>
<h3>Installing 3rd party JARs</h3>
<p>The following JAR files need to be installed to your local Maven repository:</p>
<ul>
<li>jcommon-1.0.17.jar (<a href="http://www.jfree.org/jfreechart/">JFree Common Libraries</a>)</li>
<li>jfreechart-1.0.14.jar (<a href="http://www.jfree.org/jfreechart/">JFreeChart</a>)</li>
</ul>
<p>All 3rd party JAR files are located in the JAR subfolder. They can be installed in the Maven repository using the following commands executed at the root of the repo:</p>
<code>mvn install:install-file -Dfile=JAR/jcommon-1.0.17.jar -DgroupId=org.jfree -DartifactId=common -Dversion=1.0.17 -Dpackaging=jar</code><br/>
<code>mvn install:install-file -Dfile=JAR/jfreechart-1.0.14.jar -DgroupId=org.jfree -DartifactId=chart -Dversion=1.0.14 -Dpackaging=jar</code>
<h3>Building everything</h3>
<code>cd ./ibiomes</code><br/>
<code>mvn clean package</code>
<h3>Building a particular module</h3>
<p>The code is broken down into multiple modules:</p>
<ul>
<li><strong>ibiomes-local:</strong> file/experiment parsers</li>
<li><strong>ibiomes-core:</strong> interface with iRODS (data publication, search, etc). Requires the <strong><i>ibiomes-local</i></strong> module.</li>
<li><strong>ibiomes-graphics:</strong> tools to manipulate images and generate plots.</li>
<li><strong>ibiomes-web:</strong> iBIOMES web portal. Requires the <strong><i>ibiomes-core</i></strong> and <strong><i>ibiomes-graphics</i></strong> modules.</li>
<li><strong>ibiomes-ws:</strong> REST interface for the metadata catalog. Requires the <strong><i>ibiomes-local</i></strong> module.</li>
</ul>
<p>To build a particular module, <i>cd</i> to the corresponding directory then type:</p>
<code>mvn clean package</code>