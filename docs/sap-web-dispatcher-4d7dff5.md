<!-- loio4d7dff56cab74dd591ae29e129c6b5d2 -->

# SAP Web Dispatcher

This page explains how to connect a standalone SAP Web Dispatcher through a Host Agent to SAP Cloud ALM to enable monitoring.

SAP Web Dispatcher supports the following monitoring applications:

-   [Health Monitoring](https://help.sap.com/docs/cloud-alm/applicationhelp/health-monitoring)

> ### Note:  
> Only standalone SAP Web Dispatcher is supported. SAP Web Dispatcher instances that are embedded in the \(A\)SCS instance are not supported. The setup steps described below apply exclusively to standalone SAP Web Dispatcher deployments. Using a standalone SAP Web Dispatcher is the SAP recommendation for production systems. For more information, see [SAP Note 908097](https://me.sap.com/notes/908097/E).



## Prerequisites

-   Your SAP Web Dispatcher is deployed as a standalone instance \(not embedded in the \(A\)SCS instance\).
-   You have obtained the SAP Cloud ALM service key.

    For more information, see [Managing Your Service Credentials](https://help.sap.com/docs/cloud-alm/setup-administration/service-key).

-   Under *Landscape Management* \> *Configuration* \> *Import of Subscribed SAP Services*, you have activated *Allow registration for unknown systems* under *Registration Settings*.
-   You are using at least **SAP Host Agent 722 PL72**.



## Setup in SAP Web Dispatcher

The following steps describe how to set up monitoring for a standalone SAP Web Dispatcher.

1.  Access the *Host Agent Login* as described in [Using SAP Host Agent WebUI](https://help.sap.com/docs/host-agent/host-agent-webui/using-sap-host-agent-webui).
2.  Navigate to *Configuration* \> *SAP Cloud ALM*.
3.  Choose *Register w/ Service Key*.
    1.  Paste the complete service key.
    2.  Choose *Register*.


![](images/HM_WebDispatcherMenu_ee0bfcf.png)

If there are several instances of the same SAP Web Dispatcher system, each instance is displayed separately in *Health Monitoring*.



## FAQ

-   **I don't see my SAP Web Dispatcher in Landscape Management. Where can I check if the registration worked?**

    Go to the Host Agent WebUI and navigate to *Monitoring* \> *Logging*. Open the `outsidediscovery.log` file and search for `CALM Registration`.

-   **How can I check if the values in Health Monitoring are correct?**

    Go to the Host Agent WebUI and navigate to *Monitoring* \> *Logging*. Open the `sapstartsrv.old` file and check the payload that is sent to SAP Cloud ALM.

-   **I don't see the logs in Host Agent. How can I enable them?**

    Set the trace level to 3. For more information, see [Dynamically Changing the Trace Level of SAP Host Agent](https://help.sap.com/docs/SUPPORT_CONTENT/sl/3362916650.html).


