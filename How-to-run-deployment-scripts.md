# Using Ant
## Update Running System
All the deployment scripts which weren't run in the current system are run as part of the **Create Essential Data** or create project data step of the update running system.
The update running system process can be started using the Hybris Administration Console (HAC) or using the following command:
~~~~~~~~~~
ant updatesystem -Dtenant=master
~~~~~~~~~~

If you use the command line, the file **${HYBRIS_LOG_DIR}/deploymentScripts.log** is created with the output of the console. When a deployment script fails, the details of the error are logged and the build fails.
If the update running system process takes too long on your system, you can use platform backoffice or HMC to run the scripts. Please read below.

## Run the deployment scripts only
If you would like to run all the deployment scripts which weren't run in the current system without updating the system, you could use:

~~~~~~~~~~~~~~~~~~~~~~~~~~~
ant clean all runDeploymentScripts
~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you already build the project, you don't need //clean all//. The output will be logged to ${HYBRIS_LOG_DIR}/deploymentScripts.log and ant will fail if there was an error in a deployment script.

**Warning: If your scripts require changes in the Hybris Type System like new attributes or classes, you MUST run an update running system.**

## initialize and yunitinit ant targets
These targets run the INIT deployment scripts.

## Ant error handling and logging
If there is an error in a deployment script, the ant targets **updatesystem, initialize, yunitinit and runDeploymentScripts** will fail.
The output of this ant targets is saved to **${HYBRIS_LOG_DIR}/deploymentScripts.log**.

# Platform Backoffice
Just go to **System > Deployment Scripts Manager > Execution of a deployment script** and click on the Play button.
![Tree Group in the backoffice](images/screenshot_backoffice_executions.png)

This will runs all the deployment scripts which weren't run in the current system.
**Warning: If your scripts require changes in the Hybris Type System like new attributes or classes, you MUST run an update running system.**

**Warning #2: Please restart the server after running a deployment script which contains SQL code. [#23]**

## Checking the result of the deployment scripts
Just go to **System > Deployment Scripts Manager > Execution of a deployment script** in platform backoffice.
![Execution with a stacktrace of the error](images/screenshot_backoffice_executions_with_error.png)

There you could see what deployment scripts have been run in your system. If there was an error, the newest execution result would show you which script caused it. The details of the error are field stacktrace and in the Hybris log file. In that situation you must correct the script and run it again, The extension manager will run it again and continuing running the next pending scripts.

# Hybris Management Console (HMC)
Just go to **System > Deployment Scripts Manager > Deployment Scripts Executions** in HMC. Right click on the result list and go to **Actions > Run new scripts**.
![Running Scripts in HMC](images/hmc_script_execution1.png)

This runs all the deployment scripts which weren't run in the current system.
**Warning: If your scripts require changes in the Hybris Type System like new attributes or classes, you MUST run an update running system.**

**Warning #2: Please restart the server after running a deployment script which contains SQL code. [#23]**

## Checking the result of the deployment scripts
Just go to **System > Deployment Scripts Manager > Deployment Scripts Executions** in HMC.

There you could see what deployment scripts have been run in your system. If there was an error, the newest execution result would show you which script caused it. The details of the error are in the field stacktrace and in the Hybris log file. In that situation you must correct the script and run it again, The extension manager will run it again and continuing running the next pending scripts.

# Strict error handling
If there is an error running a deployment script, all the scripts which come afterwards in any extension **won't be executed**. This prevents hundreds of error messages when only one deployment script has failed and urges the developers to correct the error as soon as possible.

# Details of the Execution of the deployment scripts
* They are executed using the **admin user** if the update running system, initialization, runDeploymentScripts were started with ant. In any other case, the current logged user on HAC or Backoffice is used to executed the scripts
* The extensions are executed following the order determined by the dependencies and followed by the **Update Running System** process.
* Inside the directory update-deployment-scripts all the deployment scripts are run alphabetically. It is recommended to use the date to order them chronologically.
* Inside every deployment script the files are run alphabetically. A good practice is to order them using a number.
* **The directory of the deployment script and the name of the Hybris extension is used as ID. After the deployment script is run, a new script execution object with his ID and the result is created. If everything went right, this deployment script is going to be run only once.**
* If the script isn't allowed to run on the current tenant or environment, it will be ignored and never run.
* **If there was an error, the execution is saved with an error result, but the extension if going to try to run this deployment script during the next update running system, until it finishes successfully.**


# Deployment scripts which run during the initialization
* **They are run before any UPDATE deployment script.** Internally they are run during the create essential or project data step of the core extension.
If you want to override changes coming from impexes in Hybris extensions run during the essential or project data step, you have these altenatives: [FAQ](FAQ)
* The extensions are executed following the order determined by the dependencies and followed by the **Initialization** process.
* Inside the directory init-deployment-scripts all the deployment scripts are run alphabetically. It is recommended to use the date to order them chronologically.
* Inside every deployment script the files are run alphabetically. A good practice is to order them using a number.
* **The directory of the deployment script and the name of the Hybris extension is used as ID. After the deployment script is run, a new script execution object with his ID and the result is created. If everything went right, this deployment script is going to be run only once.**
* If the script isn't allowed to run on the current tenant or environment, it will be ignored and never run.
* **If there was an error, the execution is saved with an error result. No other INIT deployment script is executed and no UPDATE deployment script either. You would have to initialize the database again if there was an error.**

## Tenant junit
* The deployment scripts are run as above.
* An ant built callback in buildcallbacks.xml triggers the generation of the essential and project data (and the execution of the scripts) after a `ant yunitinit` or `ant initialize -Dtenant=junit`.