<h2>Prerequisites</h2>
<ul>
<li><a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Java Development Kit (JDK) 1.7+</a></li>
<li><a href="http://maven.apache.org/">Maven</a></li>
</ul>
<h2>Building with Maven</h2>
<h3>Installing 3rd party JARs</h3>
<p>The following JAR files need to be installed to your local Maven repository:</p>
<ul>
<li>netcdfAll.jar (NetCDF)</li>
<li>jfreechart.jar, jcommon.jar (JFreeChart)</li>
</ul>
<code>mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> \
    -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging></code>
<h3>Building</h3>
cd ./ibiomes/
mvn clean package