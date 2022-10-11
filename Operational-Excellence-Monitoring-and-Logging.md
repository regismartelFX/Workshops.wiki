## Global:  
- **[Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview#overview)** is the built-in platform monitoring service that provides a single pipeline for monitoring and diagnostics data across all Azure resource types, enabling you to easily monitor, diagnose, alert, and notify of problems in your cloud infrastructure. It provides platform metrics with one minute granularity by default.
    - [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/)  
        - [What is monitored by Azure Monitor?](https://learn.microsoft.com/en-us/azure/azure-monitor/monitor-reference)  
        - [Azure Monitor service limits](https://learn.microsoft.com/en-us/azure/azure-monitor/service-limits?source=recommendations)  
        - [Azure Monitor Metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-platform-metrics#what-can-you-do-with-azure-monitor-metrics)  
        - [Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs)  
        - [Azure Monitor activity log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log?tabs=powershell#view-the-activity-log)  
        - [Azure Active Directory reports](https://learn.microsoft.com/en-us/azure/active-directory/reports-monitoring/overview-reports)  
        - 🖥️ Use policies to configure monitor and activity logs collection  
            - 🚩 You may have to use custom policies  
    - [Kusto Query Language (KQL)](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/)  
        - [KQL quick reference](https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference)  
    - Azure Service Health  
        - 🖥️ [Configure resource health alerts](https://learn.microsoft.com/en-us/azure/service-health/resource-health-alert-monitor-guide)  
        - 🚩 Alert processing rules = Maintenance windows  
        - 🚩 Experience shows that incidents may take 24+ hours before being reported in Azure Health portal  
    - ServiceNow Service Catalog Integration  
        - [Connect ServiceNow with IT Service Management Connector](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/itsmc-connections-servicenow)  
        - From SN: [Azure and ServiceNow: Integrate your IT Operations to the Microsoft Cloud](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/resource-center/solution-brief/azure-now-solution-brief.pdf)
        - Azure Marketplace: [IT Service Management Connector](https://azuremarketplace.microsoft.com/en-CA/marketplace/apps/microsoft.itsmconnector?tab=overview)  
- 🖥️ **[Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)** is a personalized cloud consultant that helps you follow best practices to optimize your Azure deployments. It analyzes your resource configuration and usage telemetry and then recommends solutions that can help you improve the cost effectiveness, performance, Reliability (formerly called High availability), and security of your Azure resources.  
    - Ensure you follow Azure best practices  
- 🖥️ **[Microsoft Cost Management](https://azure.microsoft.com/en-au/products/cost-management/#overview)** allows you to track resource usage and manage costs across all your clouds with a single, unified view, and access rich operational and financial insights to make informed decisions.  

## Infrastructure:  
- [Collect data from Azure resources](https://learn.microsoft.com/en-us/azure/azure-monitor/best-practices-data-collection#collect-data-from-azure-resources)  
- [Monitor virtual machines with Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/monitor-virtual-machine)  
- [VM insights](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-overview)  

## Application:  
- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview?tabs=net)  
- [Application Insights Overview dashboard](https://learn.microsoft.com/en-us/azure/azure-monitor/app/overview-dashboard)
- 🖥️ [By viewing an Application Insights resource in the Azure portal, you can visualize the telemetry captured from your app in a variety of ways.](https://learn.microsoft.com/en-us/training/modules/capture-page-load-times-application-insights/2-enable-application-insights)  
    - Runtime instrumentation -> built-in  
    - Build-time instrumentation -> server-side SDK  
    - Client-side instrumentation -> standard Application Insights JavaScript library  
