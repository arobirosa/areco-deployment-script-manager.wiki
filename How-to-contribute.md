# As an User
* **Use the extension for all your deployment requirements.**
* **Propose features**: If some feature is missing, just propose it. Please create a ticket explaining the idea and its benefits.
* **Report bugs**: It is encouraging to see how your own code is every day better, so don't be afraid of reporting bugs [How to report a bug](How-to-report-a-bug)
* If this extension is useful on your project, just drop me a line or start this project Github. It is nice to know the people who are using your code.

# As a Translator
* If you have translated the extension to your mother tongue, I would be very grateful if you sent me the localized files to include them in the next release.

# As a Developer
It doesn't matter if you already have experience with Hybris. More important is that you have time and you are not afraid of bringing new ideas and features.
Just send me an email explaining why you would like to join the project and I would set up the permissions.

## Tools
* SAP JDK 64-Bit 11.0.5
* Intellij IDEA 2020.2.4 Ultimate Edition. The Intellij Integration plugin don't work with newer versions
    * Integration for SAP Commerce 2019.2 plugin
    * Save Actions 2.2.0 plugin [[images/intellij_save_actions_plugin_configuration.png]]
* Git 2.25.1
   * Git Flow 1.6.1 (AVH Edition)
* SAP hybris 2005
* All running on XUbuntu 20.04.2 LTS or other Unix-like operating system
* PMD 6.21.0 (automatically installed by Ant)
* Checkstyle 8.29 (automatically installed by Ant)
* SportBugs 3.1.12  (automatically installed by Ant)
* Cobertura 2.1.1 (automatically installed by Ant)

## Development Environment
Here you will find how the set up the project to start developing or bugfixing. I assume that you are working on linux.

## Dev Database
The hsql which comes with Hybris is enough to run and test the deployment script manager. No other database is required.

## Set up of the development environment
* Create the parent directory with
~~~~~~
mkdir -p ~/no_backup/areco
cd ~/no_backup/areco
~~~~~~
* Create a local git repository using:
~~~~~~
git clone git://git.code.sf.net/p/arecodeploymentscriptsmanager/code arecodeploymentscriptsmanager-code
~~~~~~
* This creates ~/no_backup/areco/arecodeploymentscriptsmanager-code
* Open the file arecodeploymentscriptsmanager-code/.git/config and add the **git flow configuration**:
~~~~~~
[gitflow "branch"]
        master = production
        develop = master
[gitflow "prefix"]
        feature = feature/
        release = release/
        hotfix = hotfix/
        support = support/
        versiontag =
        bugfix = bugfix/
[gitflow "path"]
        hooks = /home/arobirosa/no_backup/areco/arecodeploymentscriptsmanager-1905/.git/hooks   
~~~~~~
* Change the last line to the folder of your repository
* Due to a bug in git flow, checkout the branch production locally:
~~~~~
git checkout production 
~~~~~
If you don't do this, git flow will complain saying it is configured.

* Download the hybris SAP platform.
* Extract the hybris platform and cockpit extensions inside the directory **arecodeploymentscriptsmanager-code**:
~~~~~~
unzip hybris-commerce-suite-20.05.7.zip -d ~/no_backup/areco/arecodeploymentscriptsmanager-code
~~~~~~

*  This will create the following directories:
~~~~~~
<arecodeploymentscriptsmanager-code>/hybris/bin/platform
<arecodeploymentscriptsmanager-code>/hybris/bin/modules
~~~~~~

* Go to the directory <arecodeploymentscriptsmanager-code> and run in a console:
~~~~~~
. ./setantenv.sh
ant all
~~~~~~
This will create the config folder. For windows you have to run instead the setantenv.bat file. Type the command **setantenv.bat**

* Create your own local.properties file using the file <arecodeploymentscriptsmanager-code>/hybris/config6.x/local.properties.template.
~~~~~~
cp hybris/config6.x/local.properties.template hybris/config/local.properties
~~~~~~

* Create your own localextensions.xml file using the file <arecodeploymentscriptsmanager-code>/hybris/config6.x/localextensions.xml.template.
~~~~~~
cp hybris/config6.x/localextensions.xml.template hybris/config/localextensions.xml
~~~~~~
* To be able to work on all the extensions
  1. Add the extension **arecoDeploymentScriptsExamples** to hybris/config/localextensions.xml
  2.Uncomment the extensions **arecodeploymentscriptsbackoffice** and **arecodeploymentscriptshmc** to hybris/config/localextensions.xml
* Now you are ready to compile everything. Run in a console directly in the path of the project directory **arecodeploymentscriptsmanager-code**:
~~~~~~
ant clean all yunitinit qa
~~~~~~

If you experience memory issues during the compile process, check the option **standalone.javaoptions** in the file arecodeploymentscriptsmanager-code\hybris\bin\platform\resources\advanced.properties by reducing the memory configured. _TODO Find the cause of this error_

This will compile all the Hybris extensions, the deployment manager, install PMD, Findbugs, Checkstyle and Cobertura, run all the tests and check for QA violations.

* Import the project into Intellij IDEA.

## Versioning
[Semantic Versioning 2.0.0](http://semver.org/) is used.