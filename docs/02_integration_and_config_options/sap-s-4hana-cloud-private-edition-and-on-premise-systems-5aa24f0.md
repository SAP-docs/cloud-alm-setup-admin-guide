<!-- loio5aa24f076e3b4b47839f762baa7d089a -->

<link rel="stylesheet" type="text/css" href="../css/sap-icons.css"/>

# SAP S/4HANA Cloud Private Edition and On-Premise Systems

Learn how to configure your SAP Cloud ALM deployment scenario for CTS integration.

When you enable the transport management for SAP S/4HANA Cloud Private Edition and SAP NetWeaver Application Server for ABAP on-premise, you can orchestrate the deployment of transport requests through your implementation landscape.

SAP NetWeaver Application Server for ABAP \(7.40 or higher\) can be an SAP S/4HANA on-premise system, an SAP S/4HANA Cloud Private Edition, and an ECC system, where SAP Cloud ALM integrates with the Change and Transport System \(CTS\).

To use the Change and Transport System \(CTS\) for SAP S/4HANA Cloud Private Edition and SAP NetWeaver Application Server for ABAP on-premise in an SAP Cloud ALM environment, you have to establish a connection between SAP Cloud ALM and the CTS.

Currently any kind of consistent Transport Management System \(TMS\) landscape is supported. Please note that the *Features* app always considers the last system in your landscape configuration as the production system. For more information, see [How the Features App Determines the Roles of Your Systems](https://help.sap.com/docs/cloud-alm/applicationhelp/features-status-flow#how-the-features-app-determines-the-roles-of-your-systems).

> ### Note:  
> SAP CTS projects aren't supported. In the setup, ensure that the attribute `SAP_CTS_PROJECT` isn't set to mandatory.

> ### Note:  
> Transport-related data is pushed to SAP Cloud ALM from your managed systems by setting up the integration. This includes data of the transport owner. For more information, see SAP Note [3429058](https://me.sap.com/notes/3429058).

> ### Note:  
> It's mandatory to set **CTC=1** to enable the Extended Transport Control for imports into different systems and clients other than the export system and client. For more information, see [Extended Transport Control](https://help.sap.com/docs/SAP_NETWEAVER_740/4a368c163b08418890a406d413933ba7/1b9dc2d6e59911d184810000e8a57770.html).
> 
> TMS transport groups are supported.
> 
> CTS+ is not supported.

> ### Caution:  
> Identical SIDs are not supported. This also applies to systems with different service types with the same SID. SAP Cloud ALM is considering the SID as the leading identifier for transport management.
> 
> > ### Note:  
> > For Managed Service Providers: This also applies to different customers using the same SIDs.
> 
> TMS domains with the same domain name are not supported.

> ### Caution:  
> If you want to implement landscape changes, please check what is supported and what isn't:
> 
> **Not supported:**
> 
> -   Identical SIDs are not supported. For more information, see the caution above.
> 
> -   TMS domains with the same domain name are not supported.
> 
> -   Replacing or deleting the development systems isn't supported. The transports of replaced or deleted development systems are still available in the assign pop-up, feature, *Transport Analysis* app, and *Feature Traceability* app.
> 
> -   Switching on or off client-specific transport routes isn't supported.
> 
> -   Do not perform buffer manipulations in CTS with transports managed by SAP Cloud ALM. There is no self-healing mechanism available.
> 
> -   We don't support client copies in the *Features* app. If you're creating a client copy, we suggest you first create a new client. Then, you should wait until you connect the newly created client using TMS transport routes, making it available in SAP Cloud ALM. Once you have completed the distribution into the production system of transport requests released before the client copy, you can activate the transport routes to make the new client available in SAP Cloud ALM. Mind that you need to adjust the transport buffers manually.
> 
> 
> **Partially supported:**
> 
> -   Changing delivery routes is partly supported. This means, the transport buffers need to be adjusted manually and removed systems are still reported on in the feature traceability.
> 
> -   Deleting a system from a track is partly supported. This means, the transport buffers need to be adjusted manually and the deleted system is still reported on in the *Feature Traceability* app. Also, transport requests created in the deleted systems are still available in the transport assignment.
> 
> 
> **Only supported under specific conditions:**
> 
> -   Adding new systems to a track is supported as long as no consolidation routes are changed. Mind that you need to adjust the transport buffers manually.
> 
> -   Refreshing a \(test\) system is supported if the system ID stays the same. This still means, the transport buffers and imports need to be adjusted manually. For more information, see [System Refresh](https://support.sap.com/en/alm/sap-cloud-alm/operations/expert-portal/setup-managed-services/setup-abap-740.html?anchorId=section_copy_copy_co#section_copy).
> 
> 
> Manually deleted transports in the managed system are still available in the assign pop-up, feature, *Transport Analysis* app, and *Feature Traceability* app.
> 
> We recommend avoiding manual import activities in CTS with transports managed by SAP Cloud ALM.

The following steps show you how to create a test landscape to try out the SAP Cloud ALM Deployment Management scenario without interfering with the productive TMS landscapes. You can also follow the steps to create your productive landscape. For this, you just have to use your systems instead of the described test systems.

1.  [Configuring your Transport Management System \(TMS\) on the Managed Systems](configuring-your-transport-management-system-tms-on-the-managed-systems-a9ae2e3.md).

2.  [Binding Credentials of the SAP Cloud ALM API Service Instance](binding-credentials-of-the-sap-cloud-alm-api-service-instance-6c734bd.md).

3.  [Setting Up the Managed Systems](setting-up-the-managed-systems-21e0843.md).


When you finished the steps above, you can start with the setup in the SAP Cloud ALM apps. First, you have to create a project in the *Projects and Setup* app, for this see [Projects and Setup](https://help.sap.com/viewer/877c96cf971648b09ee0d0a64f7f4fef/latest/en-US/6dd14269bc6e48ec81875f38d920ea6e.html "In the Projects and Setup app, you can manage your projects in SAP Cloud ALM.") :arrow_upper_right:. Then, you can create a feature in the *Features* app to document changes and manage the deployment to your system. For more information, see [Features](https://help.sap.com/viewer/877c96cf971648b09ee0d0a64f7f4fef/latest/en-US/1a6c29ffb3f74f0789d4bb76081eb834.html "The Features app allows you to deploy transports assigned to a feature across your system landscape. It also helps you document changes for audit purposes.") :arrow_upper_right:.

For in-depth information on the workflow of implementation in SAP Cloud ALM, see [SAP Cloud ALM for Implementation](https://support.sap.com/en/alm/sap-cloud-alm/implementation/sap-cloud-alm-implementation-expert-portal.html).



<a name="loio5aa24f076e3b4b47839f762baa7d089a__section_o5h_gl5_q2c"/>

## Virtual Systems

In SAP Cloud ALM, a target system is shown as virtual if no transports use case tasks are active in the system. You can use the `/SDF/CALM_CDM_DIAGNOSTIC` job to check if the use case tasks are working correctly. For more information about use case tasks, see [Activating the Use Case Transports](https://help.sap.com/docs/cloud-alm/setup-administration/setting-up-managed-systems?ai=true#activating-the-use-case-transports).

Before you're using virtual systems, make sure to fulfill the following prerequisites:

-   You've implemented SAP Note [3532762](https://me.sap.com/notes/3532762) in all your managed systems.

-   After implementing the note, deactivate and activate use case task *Transports: Read Landscape* in your domain controller system and client 000 again. You only have to do this for systems in client 000 where the use case task is already active. For more information, see [Activating the Use Case Transports](setting-up-the-managed-systems-21e0843.md#loio21e0843b2009480282487a08044f3f34__section_otj_mgq_mdc).

-   Diagnostic job `/SDF/CALM_CDM_DIAGNOSTIC` has run after implementing the note.

    > ### Note:  
    > Check if it has run after the note implementation. If not, run it again.
    > 
    > If you installed ST-PI 740 SP33/34/35 or 758 SP01/02/03 and implemented SAP Note [3791730](https://me.sap.com/notes/3791730) or at least ST-PI 740 higher SP36 or 758 SP03, the `/SDF/CALM_CDM_DIAGNOSTIC` job runs every hour. Otherwise, the job runs once a day.


When you've implemented SAP Note [3532762](https://me.sap.com/notes/3532762), virtual systems are detected and imports to virtual systems aren't scheduled. This means, if a virtual system is part of a CTS transport route, deployments to this virtual system aren’t scheduled.

If virtual systems are part of a transport route, your feature can only be confirmed when you replace all virtual systems by physical systems. Then, the deployment can be triggered again to deploy the transports to all systems.

> ### Caution:  
> If you have transports with already scheduled deployments to a virtual system, the deployment is performed as soon as the virtual system is replaced by a physical system in which the use case task *Transports: Import* is activated. For more information, see [Issues and Solutions](issues-and-solutions-f32dc37.md).



<a name="loio5aa24f076e3b4b47839f762baa7d089a__section_zls_yfj_gvb"/>

## Reporting Incidents

If you encounter issues while using this app, open <span class="SAP-icons-V5"></span> \(Built-In Support\) to find helpful resources and context-sensitive information, and to chat with SAP experts. You can also book a live session with the [Schedule an Expert](https://me.sap.com/app/sae) function in SAP for Me.

Create incidents for the *Features* app in [SAP for Me](https://me.sap.com/app/casecreate), under component SV-CLM-IMP-FTR .

-   **[Configuring your Transport Management System \(TMS\) on the Managed Systems](configuring-your-transport-management-system-tms-on-the-managed-systems-a9ae2e3.md "Learn how to configure your Transport Management System (TMS) on the Managed System. ")**  
Learn how to configure your Transport Management System \(TMS\) on the Managed System.
-   **[Binding Credentials of the SAP Cloud ALM API Service Instance](binding-credentials-of-the-sap-cloud-alm-api-service-instance-6c734bd.md "Learn how to get your binding credentials for the connection between the Change and
		Transport System (CTS) of your managed systems and the SAP Cloud ALM
		application.")**  
Learn how to get your binding credentials for the connection between the Change and Transport System \(CTS\) of your managed systems and the SAP Cloud ALM application.
-   **[Setting Up the Managed Systems](setting-up-the-managed-systems-21e0843.md "Learn which prerequisites you have to fulfill for all systems you want to manage from
		SAP Cloud ALM that are part of the TMS defined transport track.")**  
Learn which prerequisites you have to fulfill for all systems you want to manage from SAP Cloud ALM that are part of the TMS defined transport track.

**Parent topic:**[Enabling Transport Management](enabling-transport-management-4b74b16.md "Learn how to enable the transport management of different transport environments for SAP Cloud ALM.")

**Related Information**  


[SAP S/4HANA Cloud Public Edition](sap-s-4hana-cloud-public-edition-a4238a9.md "Enable the transport management with Adaptation Transport Organizer.")

[SAP Cloud Transport Management Service](sap-cloud-transport-management-service-8b4af2f.md "Enable the transport management for the SAP Cloud Transport Management service for SAP Cloud ALM. For general information about CTMS, see What Is SAP Cloud Transport Management.")

[Tips and Troubleshooting for Your Setups](tips-and-troubleshooting-for-your-setups-0fb29d9.md "Find information on how to fix issues.")

