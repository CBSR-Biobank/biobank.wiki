
> [[Wiki|Home]] ▸ **Development Environment**

# Biobank development environment

Follow these instructions to setup a Linux computer to be used for
building or developing software for Biobank.

## Install required software

1.  Using the Ubuntu package manager install the required packages.

    ```bash
	sudo apt-get install ant git-core gettext zip unzip
	```

1.  Follow these [[instructions|java-install]] to install the Java
    Standard Edition 6 Development Kit.

1.  Download **JBoss 4.0.5** from
    [http://www.jboss.org/jbossas/downloads/](http://www.jboss.org/jbossas/downloads/).

    For security reasons, it is better to run JBoss as a non root user
    and take other precautions given here:
    [JBoss](jboss_configuration.md). To do this, using a **root**
    account, create a jboss user account:

    ```bash
    useradd --system -d /opt/jboss -s /bin/bash jboss
	````

    and unzip the downloaded file to the jboss acount home directory
    (JBoss will then be in `/opt/jboss/jboss-4.0.5.GA`).

1.  Download **Eclipse for RCP and RAP Developers** from this
    [page](http://www.eclipse.org/downloads/packages/release/indigo/sr2).
    Make sure you download the 64-bit version if you are running
    64-bit Ubuntu.

    Extract the file to your **Eclipse Home** directory. For example,
    if my **Eclipse Home** directory is `/opt/eclipse`, then use the
    following commands (this must be done using the **root** account):

    ```bash
	mkdir /opt/eclipse
	cd /opt/eclipse
	mv eclipse-rcp-indigo-SR2-linux-gtk-x86_64.tar.gz .
	tar zxvf eclipse-rcp-indigo-SR2-linux-gtk-x86_64.tar.gz
	```

    This results in having the directory `/opt/eclipse/eclipse`.

1.  Download the **Eclipse Delta Pack** from this
    [page](http://archive.eclipse.org/eclipse/downloads/drops/R-3.7.2-201202080800/#DeltaPack)
    and copy the file to your `eclipse` subdirectory in your **Eclipse
    Home** directory. From that directory extract the files (this must
    be done using the **root** account). For example:

    ```bash
	cp eclipse-3.7.2-delta-pack.zip /opt/eclipse/eclipse
	cd /opt/eclipse/eclipse
	unzip eclipse-3.7.2-delta-pack.zip
	```

    The delta pack is required to build the client for the other
    operating systems. The delta pack version must match the version
    of Eclipse being used.

1.  Create a bash profile file to define enviroment variables. Create
    the file `/opt/jboss/.bash_profile` and add the following lines:

    ```
	export JBOSS_HOME=/opt/jboss/jboss-4.0.5.GA
    export ECLIPSE_HOME=/opt/eclipse/eclipse
	```

1.  Retrieve the Biobank source code from the GitHub repository to
    your **Biobank Source Code Home** directory. It is recommended to
    use `/opt/jboss/biobank`. Use the following commands starting with
    a shell logged into the root account.

    ```bash
	su - jboss
	cd /opt/jboss
	git clone https://github.com/cbsrbiobank/biobank.git
	cd biobank
    git submodule init
	git checkout TAG
	git submodule update
	```

    Replace `TAG` with the tag name for the version you want to build.
    To see a list of all tags use the command:

    ```bash
	git tag
	```

## Eclipse setup

1. Configure your database settings.

    ```bash
    ant init
	```

    Now edit the file named `db.properties` at the project's root
    directory and fill in with your settings.

1. Download the project dependencies.

    At the project's root directory use the following command:

    ```bash
	ant deploy-eclipse
	```

    All the required libraries are copied to the Eclipse projects.

1. Open Eclipse with the workspace pointing at the `eclipse_ws`
    directory. From the command line you can use the following
    command:

    ```bash
    <path_to_eclipse>/eclipse -data /opt/jboss/biobank/eclipse_ws &
    ```

1. From Eclipse, import the projects into the workspace: `File ->
   Import -> General -> Existing Projects into Workspace`.

1. From the `Package Explorer` pane and expand the `biobank2` project,
   and double click the `plugin.xml` file under it. On the right hand
   side of the form that pops up click on the `Launch and Eclipse
   application` link under the `Testing` heading.

1. From the main menu select `Run -> Debug configurations` and then
   select the `Arguments` tab on the right hand side of the dialog
   box. Add `--debug` to `Program arguments`.
   Then select the `Plug-ins` tab and do the following:

    1. Press the `Deselect All` button.
    1. Select `features selected below`.
    1. Select `biobank2.feature.core` and `biobank2.feature.platform`.
    1. Press the `Select required` button.

    Now press the `Debug` button to launch the Biobank client in Debug
    mode.

1. Optional: remove needless warnings about **Non-extenalize strings (NON-NLS)**.

    For project **biobank2.tests** and **biobank2.tools** do the
    following:

     1. right click on the project in the `Package Explorer` pane and select `Properties`.
     2. From the left pane in the dialog box select: ``Java Compiler -> Errors/Warnings``.
     3. Click `Enable project specific settings` to turn this setting on.
     4. Set `Non-extenalize strings (missing/unused $NON-NLS$ tag)` to `Ignore`.
     5. Click the `Apply`, followed by the `Yes` button on the dialog box that pops up.
     6. Press the `OK` button.

You may run into the following problems / issues:

* Eclipse does not have the Java 1.6 JRE.

    1. From the main menu select: `Window -> Preferences`.
    1. From the left pane in the dialog box select: `Java -> Installed JREs`.
    1. Press the `Add` button and add the path to your Java 1.6 JDK.

* Errors due to workspace compliance.

    1. From the main menu select: `Window -> Preferences`.
    1. From the left pane in the dialog box select: Java -> Compiler.
    1. Look for `Compiler compliance level` and select 1.6.


## Creating an empty database

1. Ensure the database seetings in `db.properties` (*at the project
   root*) are valid.

1. Initialize the database: `ant dbcreate`.

    Alternatively, to create the database with a user that can log in,
    use the command `ant -Ddebug=true dbcreate`. This creates the user
    with user name `testuser` and password `test`.

1. Initialize the database migration tables:

    ```
    ant flyway-init -Dflyway.initialVersion=1.6 -Dflyway.initialDescription="biobank v3100"
    ```

    This command initialize the database to the Biobank version 3.10.0 schema.

1. Optional: save a dump of the empty database to a file for later use,

    ```
    mysqldump --login-path=local biobank | gzip > biobank_empty.sql.gz
    ```

## Running tests

Before running tests, the database must be emptied: see [Creating an
   empty database](#creating-an-empty-database).

### In Eclipse

To run the tests suite in Eclipse:

1. Open the `AllTestsSuite.java` file by pressing `Ctrl-Shift T`
   (*open type*).

1. Right click on the class name, `AllTestSUite`, and select `Run As
   -> JUnit Test` from the context menu that opens up.

### Command Line

* To run the tests from the command line use the following command at
  the project's root directory:

    ```bash
	ant test
	```

    The report is written to `<project_root>/testing/html/junit-noframes.html`.

* To run the tests, with code coverage, from the command line use the
  following command at the project's root directory:

    ```bash
	ant test-emma
	```

    The report is written to `<project_root>/coverage/index.html`.

## Test configuration

This configuration allows for testing and demos. The following are created:

  * One clinic, named `Clinic1` with one contact.

  * The following studies: `Study1` and `Study2`. Both assigned the
    contact from `Clinic1`.

  * Multiple patients are created which have one collection event and one
    source specimen.

  - Two sites: `Site1` and `Site2`.

To create this confuration, follow these steps:

1. The database must be emptied: see [Creating an empty
   database](#creating-an-empty-database).

1. Add the test user to the database (if `testuser` does not yet exist):

    ```bash
    ant -Ddebug=true dbcreate-add-testuser
	```

1. Create the confiruation with this command:

    ```bash
	ant test-config-create
	```

1. Optional: a configuration that can link grandchild specimens can be
   created with the following command:

    ```bash
	ant -Dgrandchild=true test-config-create
	```

    Grandchild specimens have two parents: the aliquot they came from and the source specimen.
