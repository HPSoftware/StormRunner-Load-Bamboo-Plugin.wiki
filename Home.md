The plugin is a custom task developed in HPE for integrating the bamboo CI/CD process to HPE [StormRunner Load](http://www8.hp.com/us/en/software-solutions/stormrunner-load-agile-cloud-testing/) (SRL) capabilities.
The plugin allows the users who have an account for SRL in HPE SaaS, to run tests as part of their CI/CD process.
After you deploy the plugin in your Bamboo server, you can now add new task to one of your jobs and run it as part of the CI/CD.

You will need to configure the following fields:
* Tenant ID – Tenant ID in SRL
* Project ID – The project ID in SRL
* Test ID – the test ID in SRL
* Synchronous execution – determines if the test should run and wait until it finishes or return to the build process and check afterwards if the test failed or not.
* Define test time out duration (minutes) - Relevant only when Synchronous Execution parameter is checked. Once the task have reached the specified timeout duration, the task control will return to the plan with a timeout error message
* Username - HPE SaaS account username
* Password - HPE SaaS account password

Below you can see the configure task parameter screenshot:
 
![](https://github.com/HPSoftware/StormRunner-Load-Bamboo-Plugin/blob/master/srl-plugin-configuration.png)
Afterwards you will run the plan and the task will be executed as part of it.
You will be able to see the task progress in the UI:
 
![](https://github.com/HPSoftware/StormRunner-Load-Bamboo-Plugin/blob/master/srl-plugin-run-example.png)
The task will be considered as a success (failed or passed) in case one of the following statuses occurred:
FAILED, PASSED.

The task will be considered as failure in case one of the following statuses occurred:
SYSTEM_ERROR, HALTED, STOPPED

See Use the Bamboo Plugin on the page below:<br></br>
http://hpe-stormqa.s3.amazonaws.com/en/Latest/Content/Storm/t_JenkinsIntegration.htm

