<!-- loio752cac81b9b540029791c515f9f16ac3 -->

# SAP Customer Data Platform

This page explains how to connect SAP Customer Data Platform to SAP Cloud ALM to enable monitoring.

Currently, SAP Customer Data Platform supports the following monitoring applications:

-   [Integration & Exception Monitoring](https://help.sap.com/docs/cloud-alm/applicationhelp/integration-exception-monitoring)

    For more information on the monitoring content, see: [SAP Customer Data Platform](https://support.sap.com/en/alm/sap-cloud-alm/operations/expert-portal/integration-monitoring/calm-cdp.html).




## Prerequisites

-   You have a subscription for SAP Customer Data Platform.

-   The information for your system or service has been imported to the *Landscape Management* app in SAP Cloud ALM. This happens daily with an automatic landscape import job. After subscribing to SAP Cloud ALM, you need to wait up to 24 hours for the job to run, for the first time.

-   You've configured the Log Connector for SAP Customer Data Platform, as described in [Configuring the Log Connector](https://help.sap.com/docs/customer-data-platform/user-guide/configuring-log-connector).



## Setup in SAP Customer Data Platform

To send logging data to SAP Cloud ALM, set up the log connector in SAP Customer Data Platform: [Configuring the Log Connector](https://help.sap.com/docs/customer-data-platform/user-guide/configuring-log-connector).

1.  **Find the system number for your SAP Customer Data Platform tenant:**
    1.  Log in to SAP Cloud ALM.
    2.  Navigate to *Operations* \> *Landscape Management*.
    3.  In the left-hand side menu, select *Services & Systems*.
    4.  In the search field, enter SAP Customer Data Platform.
    5.  In the results list, locate your SAP Customer Data Platform tenant and note the value in the *System Number* column. If multiple entries appear, use the tenant name or URL in the details pane to identify the correct one.

2.  Request the connection to SAP Cloud ALM:

    Under [http://me.sap.com/getsupport](http://me.sap.com/getsupport), create an SAP support case.

    In the case, state that you want to connect your SAP Customer Data Platform tenant to your SAP Cloud ALM tenant and include the following information:

    -   SAP Customer Data Platform tenant name/URL
    -   The system number you noted down in step 1.
    -   SAP Cloud ALM tenant name/URL
    -   Any relevant region or subaccount details.




## Setup in SAP Cloud ALM

The integration between SAP Cloud ALM and many SAP cloud services is orchestrated by [SAP-Managed Connectivity](https://help.sap.com/docs/cloud-alm/setup-administration/sap-managed-connectivity).

SAP-managed connectivity uses SAP's infrastructure for OpenTelemetry-based data collection to report monitoring data to SAP Cloud ALM.

To activate the data collection, activate the monitoring in the respective SAP Cloud ALM monitoring app. By activating the data collection, you also give consent for the data exchange.

For details, check the documentation for the supported use cases:

-   [Activate the data collection for Integration and Exception Monitoring](https://help.sap.com/docs/cloud-alm/applicationhelp/configuring-integration-monitoring)

