## General:  
- [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/)  
- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview#overview)  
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

## Infrastructure:  
- [Collect data from Azure resources](https://learn.microsoft.com/en-us/azure/azure-monitor/best-practices-data-collection#collect-data-from-azure-resources)  
- [Monitor virtual machines with Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/monitor-virtual-machine)  
- [VM insights](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-overview)  

## Application:  
- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview?tabs=net)  
- 🖥️ [By viewing an Application Insights resource in the Azure portal, you can visualize the telemetry captured from your app in a variety of ways.](https://learn.microsoft.com/en-us/training/modules/capture-page-load-times-application-insights/2-enable-application-insights)  
    - Runtime instrumentation -> built-in  
    - Build-time instrumentation -> server-side SDK  
    - Client-side instrumentation -> standard Application Insights JavaScript library  
