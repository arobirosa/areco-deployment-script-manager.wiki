### Installation
* [Download the latest version of the project](https://github.com/arobirosa/areco-deployment-script-manager/releases) if your are using SAP Commerce Cloud (hybris) 6.x or later
* Unpack the file.
* Create a new directory in your project for third-party extensions like hybris/bin/third-party
* Copy the extension **arecoDeploymentScriptsManager** to that directory. This extension contains the core classes and Hybris items used by the Deployment Manager.
* If your project uses Platform Backoffice, copy the extension **arecodeploymentscriptsbackoffice** to that directory. This extension contains required backoffice configuration
* If your project uses HMC, copy the extension **arecodeploymentscriptshmc** to that directory. This extension contains required hmc configuration
* Add the following line to the file <Hybris Installation Directory\>/config/localextensions.xml:

~~~
   <extension name="arecoDeploymentScriptsManager" />
   <extension name="arecodeploymentscriptsbackoffice"/> <!-- If your project uses platform backoffice, this extension is required -->
   <extension name="arecodeploymentscriptshmc"/> <!-- If your project uses hmc, this extension is required -->
~~~

* In the file **config/local.properties** configure the following settings:
    * **deploymentscripts.environment.current**: The predefined environments, group of servers with the same test data, are DEV, TEST, INT and PRODUCTION. This setting must be defined in every machine where you run the extension
    * **deploymentscripts.impex.locale**: It contains the code of the locale used to import the impex files. The default one is "en_US" but you could change it to "de_DE" (Germany).  The value of this setting must be the same in all servers to avoid errors when importing doubles and dates
    * **deploymentscripts.createdata.type**: Deployment Scripts run during the create essential data step by default. If your project heavily uses the create project data step to import test data, product information and content and synchronize it, you may want to set this property to **PROJECT**
* Run a **ant clean all**.

Now you can write your deployment scripts and they will be run automatically on the next **Update Running System**

#### If you are using Hybris 4
  * Please use the version 1.4.4 and install the extension arecoDeploymentScriptsManager which includes the hmc configuration. Newer releases of the Deployment Manager don't support Hybris 4.x
  * Open the file arecoDeploymentScriptsManager/resources/arecoDeploymentScriptsManager-spring.xml
  * Remove the component scanning configuration for Hybris 6.x or 5.x.
  * Uncomment the scanning configuration required by Hybris 4.x. This turns on the tenant scope.
  * Run a **ant clean all**.

### Updates about releases
If you want to receive a notification when there is a new release, you have two alternatives:

* Create an account in GitHub and **watch** this project for new releases
* Subscribe to the [release mailing list](https://sourceforge.net/p/arecodeploymentscriptsmanager/mailman/arecodeploymentscriptsmanager-releases/)

The blog on SourceForge is outdated and it won't be used.

### Junit and other slave tenants
* Turn on the extension on these tenants using **HAC > Tenants > Junit > View**

### How to update the extension
* Download the latest release
* Delete the directories with the old Areco extensions
* Unpack the latest version.

### Migration of the Hybris create project and essential data scripts
* Put all your old impex scripts in an init deployment script. The Hybris scripts are in resources/impex
* Run an initialization in a test database.
* Correct the errors in the scripts. You may have to change the order of the scripts.

#### If you don't want to migrate your old impexes

If you have too many old impexes with errors or you don't get any budget to do the migration, you could do the following to **start using the Areco Deployment Manager as soon as possible**:
1. Create a new empty hybris extension. **There you will write your deployment scripts. This will be the only place.**
2. Add as dependency of the new extension your current last extension which is usually the storefront. This way the new deployment scripts can use all the classes and data of the other extensions

Now you can write **update deployment scripts** on that extension which will use all classes and data imported by your old impexes. These update deployment scripts will run after all other extensions. If you write **init deployment scrips**, they will run inside the core extension and cannot depend on the old impexes. This is a limitation of the initialization process inside the junit tenant.

Later you can slowly convert the old impexes to deployment scripts.

**Without the migration of your old impexes, any import error will affect your new deployment scripts and if your integration tests heavily depend on test date created by the impexes, the tests will be unstable. If you want reliable deployments and integration tests, you need to migrate the old impexes. **

### Additional steps
* Out-of-the-box all members of the admin groups can run areco deployment script. If your organization has deployment managers which aren't administrators, you must create a new user group and give them read and write permissions over the hybris type ScriptExecution and read permissions over DeploymentEnvironment and ScriptExecutionResult.
* Change your Jenkins configuration to run the scripts after each deployment
* Add to each server the properties of the Deployment Manager
* Inform the team that after the installation of the deployment manager, they must start using deployment scripts to change data during the deployments. Manual changes or patching using HMC or the Cockpits to configure the servers **must** be avoided
* Ask your team to read [How to write deployment scripts](How-to-write-deployment-scripts) and [How to run deployment scripts](How-to-run-deployment-scripts)
* After an update running system of the master tenant, it might be required to turn on the extension in the junit tenant.

### Installation effort
The installation of the Deployment Manager in a project with Hybris 5.3 and around 33 ImpEx files took:

* Install extension and configure servers: 4 hours
* Migrate impex scripts to init deployment scripts: 7 hours
* Correct errors in the impex scripts or in code: 10 hours

At the end all the unit and integration tests of the deployment manager must be running successfully.