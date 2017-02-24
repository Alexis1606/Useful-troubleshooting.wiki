Symptoms:
- When deploying to IIS, only the file list is shown and not the application

Solution:
- Configure pool with asp.net 4.0
            pipeline integrated
- Web.config
         <system.webServer>
                 <modules runAllManagedModulesForAllRequests="true"/>
         </system.webServer>
