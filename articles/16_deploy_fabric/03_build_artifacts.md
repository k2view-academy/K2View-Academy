# Build Artifacts

Building a Fabric project compiles the Java sources of each Logical Unit and packages them into deployment artifacts. The output per LU is:

- **ludb.jar** — compiled Java bytecode
- **ludbXMLs.zip** — LU configuration and schema metadata

These artifacts are the input for the deployment phase. They can be built and deployed in one step, or built once and deployed to multiple environments separately.

> Building artifacts requires the Fabric package to be available, either installed on a server or provided as a Docker image. Fabric itself does not need to be running.

<studio>

## Build from Fabric Studio

To build artifacts in the Fabric Studio:

1. Right-click the **object** (for example, **Web Services**) and click **Build Deploy Artifacts**. A notification displays following a successful build.

<img src="images/16_03_offline_deploy1.png" alt="Build Deploy Artifacts" style="zoom: 80%;" />

2. Right-click the same **object** and select **Open Folder**. Windows Explorer opens at:  
   `[Your PC Folder]\K2View Fabric Studio\Projects\[Project Name]\Implementation\LogicalUnits\[LU Name]`

3. Locate the generated **ludb.JAR** and **ludbXMLs.ZIP** files.

</studio>

## Build on a Server using buildArtifacts.sh

Run `buildArtifacts.sh` on a server to compile and package the project artifacts. The script is located under `$FABRIC_HOME/fabric/scripts`.

**Usage:**

~~~
./buildArtifacts.sh -pd <PATH_TO_PROJECT> [options]
~~~

**Options:**

The options are passed as command-line arguments. They can also be set as environment variables before running the script, although passing them as arguments is the recommended approach.

<table>
<thead>
<tr>
<th><p><strong>Option</strong></p></th>
<th><p><strong>Environment Variable</strong></p></th>
<th><p><strong>Description</strong></p></th>
<th><p><strong>Default</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>-pd / --project-dir</p></td>
<td><p>PROJ_DIR</p></td>
<td><p>Path to the project directory. The folder name must match the .k2proj file name. Mandatory.</p></td>
<td><p></p></td>
</tr>
<tr>
<td><p>-l / --lu-type-name</p></td>
<td><p>LUTNAME</p></td>
<td><p>LU name(s) to build. Accepts a comma-separated list (e.g., -l Customer,Orders).</p></td>
<td><p>All LUs in the project</p></td>
</tr>
<tr>
<td><p>-d / --output-direction</p></td>
<td><p>OUTDIR</p></td>
<td><p>Output directory for generated artifacts.</p></td>
<td><p>&lt;project&gt;/Implementation/LogicalUnits</p></td>
</tr>
<tr>
<td><p>-pn / --project-name</p></td>
<td><p>PROJ_NAME</p></td>
<td><p>Project name override.</p></td>
<td><p>Project folder name</p></td>
</tr>
<tr>
<td><p>-v / --jdk-version</p></td>
<td><p>JDK_VERSION</p></td>
<td><p>JDK version for compilation.</p></td>
<td><p>21</p></td>
</tr>
<tr>
<td><p>-jd / --java-dependencies</p></td>
<td><p>JAVA_DEPS</p></td>
<td><p>Downloads the project's Java dependencies with Maven into the project <code>lib</code> folder before compiling. Set to <code>all</code> to use every <code>java-dependencies.xml</code> file under the project directory, or to the path of a specific Maven POM file. See <a href="#download-java-dependencies-with-maven">Download Java Dependencies with Maven</a>. Available starting from Fabric V8.5.4.</p></td>
<td><p>No download</p></td>
</tr>
<tr>
<td><p>-ms / --maven-settings</p></td>
<td><p>MAVEN_SETTINGS</p></td>
<td><p>Path to a Maven <code>settings.xml</code> file used to download the Java dependencies, for example to use a private repository and credentials. Used only together with <code>-jd</code>. Available starting from Fabric V8.5.4.</p></td>
<td><p>The build machine's Maven settings (<code>~/.m2/settings.xml</code>)</p></td>
</tr>
<tr>
<td><p>-h / --help</p></td>
<td><p></p></td>
<td><p>Displays usage information.</p></td>
<td><p></p></td>
</tr>
</tbody>
</table>

**Example — build all LUs:**

~~~bash
./buildArtifacts.sh -pd /opt/apps/MyProject
~~~

**Example — build specific LUs into a custom output directory:**

~~~bash
./buildArtifacts.sh -pd /opt/apps/MyProject -l Customer,Orders -d /tmp/artifacts
~~~

After a successful build, each LU folder under the output directory contains `ludb.jar` and `ludbXMLs.zip`.

### Download Java Dependencies with Maven

This step is optional. Starting from Fabric V8.5.4, instead of committing third-party JAR files into the project's `lib` folder, you can list them in a Maven POM file (usually `java-dependencies.xml`) and add the `-jd` option. Maven then downloads them, including transitive dependencies, into `lib` before compiling. Without `-jd`, the build works as before. Maven (`mvn`) must be installed on the build machine.

~~~xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>my.project</groupId>
  <artifactId>my-project-deps</artifactId>
  <version>1.0</version>
  <dependencies>
    <dependency>
      <groupId>org.apache.commons</groupId>
      <artifactId>commons-lang3</artifactId>
      <version>3.14.0</version>
    </dependency>
  </dependencies>
</project>
~~~

~~~bash
./buildArtifacts.sh -pd /opt/apps/MyProject -jd all
~~~

- `-jd all` uses every `java-dependencies.xml` under the project directory. `-jd <FILE>` uses one POM file.
- To use a private repository or credentials, pass a Maven `settings.xml` with `-ms`.
- If a download fails, the build stops and no artifacts are built.
- Downloaded JARs stay in `lib`. After changing a dependency version, remove the old JAR or build from a clean checkout.

## Next Step

Once artifacts are built, deploy them to the target Fabric server. See [Deploy a Project](/articles/16_deploy_fabric/04_deploy_project.md).



[![Previous](/articles/images/Previous.png)](/articles/16_deploy_fabric/02_deploy_from_Fabric_Studio.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](/articles/16_deploy_fabric/04_deploy_project.md)
