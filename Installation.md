<h2>Steps</h2>
<ol>
<li>Install iRODS server and client tools</li>
<li>Populate iBIOMES metadata catalog</li>
<li>Install iBIOMES library and client tools</li>
<li>Optional: deploy the iBIOMES web portal</li>
</ol>
<h2>System requirements</h2>
<ul>
<li>iRODS: gcc (or cc) compiler and the standard include files and libraries</li>
<li>iBIOMES: Java 1.7 +</li>
<li>iBIOMES web portal (optional): Apache Tomcat server</li>
</ul>

<h2>1. Install iRODS server and client tools</h2>
<ol>
<li>Download the <a class="link" href="https://www.irods.org/download.html">latest iRODS release</a> and run <span class="code">./irodssetup</span>. This script will install the iRODS server, the iCAT database, and the client tools (i-commands).</li>
<li>If necessary open a range of ports to allow parallel transfers, and make sure these ports are specified in the <a class="link" href="https://www.irods.org/index.php/Specifying_Ports">iRODS server config file</a>.</li>
<li>Set the <span class="code">$IRODS_HOME</span> environment variable to point to the root of the extracted directory and add <span class="code">$IRODS_HOME/clients/icommands/bin</span> to your path</li>
</ol>

<code>
export IRODS_HOME=/IRODS/INSTALL/DIR<br/>
export PATH=$PATH:$IRODS_HOME/clients/icommands/bin
</code>

<p>Notes:</p>
<ul>
<li>It is recommended to just use the Postgresql download that they offer during the install as the database management system for iCAT.</li>
<li>GSI authentication is not necessary to run iBIOMES.</li>
</ul>
<p>Once the installation is complete launch the irods server:</p>
<code>irodsctl -start</code>
<p>If you need to stop the server type:</p>
<code>irodsctl -stop</code>

<p>To test out your iRODS server, install the i-commands (without the iRODS server or iCAT) on a different machine (e.g. home computer, XSEDE node) and try to browse the server data using the 'ils' and 'icd' commands (see <a href="https://www.irods.org/index.php/icommands" target="_blank">i-commands</a> manual for more information).
It is recommended to go through the <a href="https://www.irods.org/index.php/Tutorial">iRODS tutorial</a> if you have not used iRODS or the i-commands before.
</p>
<p>See the <a href="https://www.irods.org/index.php/Installation" target="_blank">iRODS installation documentation</a> for more details.</p>

<h2>2. Populate metadata catalog</h2>
<p>Nothing to do here yet (use catalog deployed on CHPC server)</p>

<h2>3. Install iBIOMES library and client tools</h2>
<ol>
<li>Download and untar <a class="link" href="">ibiomes.tar.gz</a></li>
<li>Set the <span class="code">$IBIOMES_HOME</span> environment variable to point to the root of the extracted directory and add <span class="code">$IBIOMES_HOME/scripts</span> to your $PATH</li>
</ol>

<code>
export IBIOMES_HOME=/IBIOMES/INSTALL/DIR<br/>
export PATH=$PATH:$IBIOMES_HOME/scripts
</code>

<p>You can also install the iBIOMES tools on a remote resource (e.g. home computer, XSEDE node) if you need to copy and register data from there.
See the <a class="link" href="documentation.jps">documentation page</a> for usage of the iBIOMES command-line interface.</p>

<h2>4. Deploy iBIOMES web portal</h2>
<p>
If you do not want to deploy your own web portal, you can use the one here: 
<a href="http://ibiomes.chpc.utah.edu/" target="_blank">http://ibiomes.chpc.utah.edu/</a>.
To deploy your own iBIOMES portal instance:
</p>

<ol>
<li>Install a web server (e.g. <a class="link" href="http://tomcat.apache.org/" target="_blank">Apache Tomcat server</a>)</li>
<li>Download and deploy WAR file <a>ibiomes-web.war</a></li>
</ol>
