<!-- loioa4238a9e586046268a1de5ea03ec6930 -->

<link rel="stylesheet" type="text/css" href="../css/sap-icons.css"/>

# SAP S/4HANA Cloud Public Edition

Enable the transport management with Adaptation Transport Organizer.

By enabling transport management for SAP S/4HANA Cloud Public Edition with the Adaptation Transport Organizer \(ATO\), you can manage the deployment of transport requests through your implementation landscape.

To use the Adaptation Transport Organizer \(ATO\) in your SAP Cloud ALM environment, you have to establish a connection between your SAP Cloud ALM tenant and your SAP S/4HANA Cloud Public Edition landscape.

> ### Note:  
> If you have multiple SAP Cloud ALM tenants, you should only connect your SAP S/4HANA Cloud Public Edition tenants to your productive SAP Cloud ALM tenant.



<a name="loioa4238a9e586046268a1de5ea03ec6930__section_iqv_ndc_ybc"/>

## Getting the Binding Credentials of the SAP Cloud ALM API Service Instance

Depending on when you requested the SAP Cloud ALM tenant provisioning, there are differences in receiving the SAP Cloud ALM API binding credentials.

The following sections show you what to do depending on when you requested SAP Cloud ALM. For more information, see also [Retrieving Service Credentials](retrieving-service-credentials-448f9f1.md).



### On or after October 16, 2023

The required service credentials have already been generated automatically as part of the provisioning of your SAP Cloud ALM tenant.

You can access your credentials in the SAP BTP cockpit or in the *Landscape Management* app, as described in [Managing Your Service Credentials](managing-your-service-credentials-87b7851.md).



### Between June 12, 2023 and October 16, 2023

You only need to create manually a new instance for the SAP Cloud ALM API if you want to use the Deployment scenario described here. For this, see section *Create or Update an Instance* in [Enabling SAP Cloud ALM API](enabling-sap-cloud-alm-api-704b5dc.md).

Make sure to paste the following JSON code into the text editor as:

```
{

    "xs-security": {

        "xsappname": "<your-instance-name>",

        "authorities": [

                                             "$XSMASTERAPPNAME.imp-cdm-feature-display-ui",

                                             "$XSMASTERAPPNAME.imp-cdm-feature-manage-ui"

        ]

    }

}


```



### Before June 12, 2023

If you haven't created the SAP Cloud ALM API service instance, follow the steps in [Enabling SAP Cloud ALM API](enabling-sap-cloud-alm-api-704b5dc.md) to get the binding credentials.

Example of the binding credential in the SAP BTP cockpit for SAP Cloud ALM subaccount:

![](images/1_f79e68a.png)

Example for the binding credential in the SAP BTP cockpit for SAP Cloud ALM subbacount where the Cloud Foundry environment hasn't been activated yet:

![](images/2_e8a312d.png)



<a name="loioa4238a9e586046268a1de5ea03ec6930__section_i1h_2n3_wwb"/>

## Procedure

The following steps establish a bidirectional mTLS connection between each of your SAP S/4HANA Cloud tenants and SAP Cloud ALM. The setup has two communication channels with different purposes:

-   Outbound \(SAP S/4HANA → SAP Cloud ALM\): Your SAP S/4HANA Cloud tenants automatically push transport events \(exports, imports, retries, and status changes\) to SAP Cloud ALM.

-   Inbound \(SAP Cloud ALM → SAP S/4HANA\): SAP Cloud ALM triggers transport actions directly on your SAP S/4HANA Cloud tenants via BTP destinations.


> ### Caution:  
> To enable the assignment of SAP S/4HANA Cloud Public Edition transports, you have to establish a communication arrangement for your development tenants and test tenants with SAP Cloud ALM. You can assign ATO transports of DEV tenants that were created up to one year before the first communication with SAP Cloud ALM.
> 
> Transports exported from your development system or imported to your test system only show the correct transport status after you’ve established the communication arrangement for **both** your development and test tenant.
> 
> In case you provision a production tenant later, make sure to establish the communication arrangement before the first import to production. Otherwise, you lose the transport status. There is no option to resynchronize the data.

1.  Create a service key/service binding for mTLS authentication in your SAP Cloud ALM subaccount in the SAP BTP Cockpit as described in [Create a Service Key for mTLS Authentication](https://help.sap.com/docs/cloud-alm/apis/creating-service-keys-mtls?ai=true). This creates the binding credentials JSON with two certificate files you need create inbound and outbound users.

    The binding credentials JSON you created contains all the values you need for the next steps. You need the following fields for the next steps:

    -   endpoints.API: used as host name for the communication system

    -   uaa.url: used to build the token endpoint for the communication system

    -   uaa.certurl: used to created the mTLS endpoint for the communication system

    -   uaa.clientid: used as the OAuth 2.0 Client ID for the outbound user


    > ### Note:  
    > We recommend to use an existing service instance with *SAP Cloud ALM API* as *Service* type to create your service keys.
    > 
    > In case you don't have an existing service instance or want to create a specific service instance for this setup, create the instance as described here [Enabling SAP Cloud ALM API](https://help.sap.com/docs/cloud-alm/setup-administration/enabling-sap-cloud-alm-api?locale=en-US). Also see SAP Note [3806018](https://me.sap.com/notes/3806018).

2.  Create a communication system in the *Communication System* app that represents the SAP Cloud ALM tenant you want to communicate with.

    For more information about communication systems in SAP S/4HANA Cloud context, see [Communication Management](https://help.sap.com/docs/SAP_S4HANA_CLOUD/0f69f8fb28ac4bf48d2b57b9637e81fa/2e84a10c430645a88bdbfaaa23ac9ff7.html?locale=en-US).

    > ### Note:  
    > The following steps have to be performed for every tenant you want to establish a connection.

    1.  In the *Communication Systems* app, set up a new communication system by choosing *New*.

        Set up a communication system using any ID in the *System ID* field and with a reasonable name \(for example the tenant name, you want to communicate with\) in the *System Name* field.

        ![](images/com_40424c5.png)

    2.  Choose *Create*.

    3.  In the *Host Name* field, add the root URL without `/api` from the SAP Cloud ALM API \(see step 1\). For example: eu10.alm.cloud.sap.

        ![](images/host_d662475.png)

        You can copy the root URL from the *Form* or *JSON* dialog of your instance in the SAP BTP Cockpit.

        ![](images/from_6d14ae3.png)

        ![](images/json_ab6d525.png)

    4.  In the *Port* field, enter *443*.

        ![](images/port_68249a8.png)

    5.  In the *Token Endpoint* field, add a token URL based on the UAA url from your SAP Cloud ALM API instance and add `/oauth/token` at the end of the URL. For example: https://tenant-name.authentication.eu10.hana.ondemand.com/oauth/token.

        The token URL in the binding credential JSON file looks like the following example: `"url": "https://tenant-name.authentication.eu10.hana.ondemand.com"`

        ![](images/Create_Outbound_User_474d537.png)

    6.  In the *mTLS Endpoint* field, add the certurl from the service binding you created and add `/oauth/token` at the end of the url. For example: https://tenant-name.authentication.**cert**.eu10.hana.ondemand.com/oauth/token

        For more information about token endpoints, see [Implementing Custom Token Retrieval from SAP Authorization and Trust Management Service with mTLS](https://help.sap.com/docs/btp/sap-business-technology-platform/implementing-custom-token-retrieval-from-sap-authorization-and-trust-management-service-with-mtls?version=Cloud&ai=true).


3.  Create a new inbound user to allow the communication from SAP S/4HANA to SAP Cloud ALM.

    1.  Go to the *Users for Inbound Communication* section in the *Communications Systems* app and choose *\+*.

        ![](images/in_6f73cfc.png)

    2.  As *Authentication Method*, choose *SSL Client Certificate* and enter a User Name/Client ID.

    3.  Select *New User*.

    4.  In the next dialog, upload your certificate.

        > ### Note:  
        > For this, you need the certificate-only file. The certificate file can be generated from the x509 service key using the special JSON. The certificate file then has to be modified to *.pem* format. For more information, see [Create a Service Key for mTLS Authentication](https://help.sap.com/docs/cloud-alm/apis/creating-service-keys-mtls?ai=true).
        > 
        > You can use this script to generate the certificate-only file [SAP Cloud ALM APIs with mTLS](https://github.com/SAP-samples/cloud-alm-api-examples/tree/main/mtls-setup).

        > ### Note:  
        > We recommend to deactivate the password of the user.


4.  Create a new outbound user to allow the communication from SAP Cloud ALM to SAP S/4HANA.

    1.  Go to the *Users for Outbound Communication* section in the *Communication Systems* app and choose *\+*.

        ![](images/Create_Outbound_User_414da4f.png)

    2.  As *Authentication Method*, choose *OAuth 2.0*.

    3.  Enter your OAuth 2.0 Client ID based on the client ID from your SAP Cloud ALM API instance.

        > ### Note:  
        > You find the client ID in the UAA section of the binding credential JSON. The structure is the following: "clientid": "instance-name!b123456|sapcloudalm!b456789".

    4.  As *Client Authentication*, choose *mTLS*.

    5.  Upload your SSL Client Certificate.

        ![](images/se_305f64a.png)

        > ### Note:  
        > The certificate file can be generated from the x509 service key using the special JSON. For more information, see [Create a Service Key for mTLS Authentication](https://help.sap.com/docs/cloud-alm/apis/creating-service-keys-mtls?ai=true).
        > 
        > The certificate has to be an SAP S/4HANA compatible format. For this, you need the combined certificate and key pfx file.
        > 
        > You can use this script to generate the combined certificate and key pfx file [SAP Cloud ALM APIs with mTLS](https://github.com/SAP-samples/cloud-alm-api-examples/tree/main/mtls-setup).
        > 
        > Alternatively, you can use the following OpenSSL command:
        > 
        > `openssl pkcs12 -export -out certificate.pfx -in certificate.pem -inkey key.pem -passin pass:root -passout pass:root`

    6.  After you uploaded the certificate, the dialog for the new outbound user is displayed again. Make sure that for the authentication method *OAuth 2.0* and for the client authentication *mTLS* are selected.

        > ### Tip:  
        > In the *Manage Client Certificates* app, you can check and manage your certificates.


5.  Create a communication arrangement in the *Communication Arrangement* app based on scenario SAP\_COM\_0690 and use the system that you created in step 2.

    The communication arrangement activates the ATO integration. It links the communication system, inbound user, and outbound user to enable the outbound services that push transport events from SAP S/4HANA to SAP Cloud ALM.

    ![](images/SAP_Calm_ATO_0690_740e224.png)

    1.  Assign the system that you created in step 2 of this guide.

        > ### Note:  
        > This automatically fills out the fields for Inbound Communication and Outbound Communication.

        ![](images/com_e900977.png)

    2.  Go to the *Outbound Services* section in the *Communication Arrangement* app. In this section you can find the following four outbound services.

        -   SAP Cloud ALM for implementation - Deployment Management Export

        -   SAP Cloud ALM for implementation - Deployment Management Import

        -   SAP Cloud ALM for implementation - Deployment Management Retry

        -   SAP Cloud ALM for implementation - Deployment Management Status Change


        In each of this outbound services, the same entries have to be filled out by you.

        ![](images/Outbound_Service_48c12fa.png)

        Make sure that the *Service Status* is marked as *Active* and that the *Port* entry is filled out with 443.

        In the *Job Execution Details* section, the *Job Status* doesn't have to be checked as this will be scheduled automatically in the background.

    3.  In the *Run Every* field, enter 5 minutes.

        The *Package Size* entry can be ignored.

    4.  Choose *Save*.


6.  Create destinations in the SAP BTP Cockpit to complete the inbound channel from SAP Cloud ALM. This informs SAP Cloud ALM where to send transport actions and how to authenticate them.

    1.  Go to the SAP BTP Cockpit and open the *Destination Certificates* tab.

    2.  Select *Import* and upload your *pfx* certificate file.

        > ### Note:  
        > You can ignore the error "Failed to display certificate content". After you entered your password in step h, the certificate can be used.

    3.  Open the *Destinations* tab.

    4.  Create a destination for each system, for example, DEV and PROD.

    5.  The destination *Name* has to start with `CALM_FTR_ATO_`. Then, you have to append your *Global Tenant ID* at the end of your destination name. For example, CALM\_FTR\_ATO\_74558820099.

        > ### Note:  
        > You can check the *System Number* which corresponds to the *Global Tenant ID* in the *Landscape Management* app.

    6.  For *Authentication*, choose *ClientCertificateAuthentication*.

    7.  For *Key Store Location*, choose the *pfx* certificate file you uploaded.

    8.  Enter your *Key Store Password*.

    9.  For *URL*, enter the *Service URL/Service Interface* URL from the *Communication Arrangements* app without the final /.

        > ### Caution:  
        > You have to remove the **/** at the end of the URL.

    10. In the *Description*, we recommend to add the system for which you're using the destination.



What you have set up:

-   Each S/4HANA Cloud tenant \(DEV, TEST, PROD\) has a communication arrangement \(SAP\_COM\_0690\) that pushes transport events to SAP Cloud ALM every 5 minutes via OAuth 2.0 + mTLS.

-   SAP Cloud ALM has a BTP destination per tenant that allows deployment management to trigger transport actions back to SAP S/4HANA Cloud via SSL Client Certificate.




<a name="loioa4238a9e586046268a1de5ea03ec6930__section_sfl_qyk_gxb"/>

## Information About Available Outbound Services

The following list contains the currently available outbound services:

-   Export: This outbound scenario reacts to exported ATO collection versions

-   Import: This service notifies SAP Cloud ALM about imports that were performed by ATO

-   Retry: Retries failed communication between ATO and SAP Cloud ALM

-   Status Change: This service reacts to ATO status changes and sends these changes to SAP Cloud ALM


> ### Note:  
> The collector jobs can only react to future events once they are activated. Past actions before the activation are not collected. For example, if you import transports with the *Import Collection* app in SAP S/4HANA Cloud Public Edition before you have established a communication arrangement for your development tenants and test tenants with SAP Cloud ALM, no import status is sent to SAP Cloud ALM.



## Information About Available Inbound Services

With the inbound scenario, transport actions can be triggered by SAP Cloud ALM from the ABAP Platform Cloud tenant towards the Adaptation Transport Organizer.

The following list contains the currently available inbound services:

-   Create transports

-   Assign transports

-   Deploy transports




<a name="loioa4238a9e586046268a1de5ea03ec6930__section_zls_yfj_gvb"/>

## Reporting Incidents

If you encounter issues while using this app, open <span class="SAP-icons-V5"></span> \(Built-In Support\) to find helpful resources and context-sensitive information, and to chat with SAP experts. You can also book a live session with the [Schedule an Expert](https://me.sap.com/app/sae) function in SAP for Me.

Create incidents for the *Features* app in [SAP for Me](https://me.sap.com/app/casecreate), under component SV-CLM-IMP-FTR .

**Parent topic:**[Enabling Transport Management](enabling-transport-management-4b74b16.md "Learn how to enable the transport management of different transport environments for SAP Cloud ALM.")

**Related Information**  


[SAP S/4HANA Cloud Private Edition and On-Premise Systems](sap-s-4hana-cloud-private-edition-and-on-premise-systems-5aa24f0.md "Learn how to configure your SAP Cloud ALM deployment scenario for CTS integration.")

[SAP Cloud Transport Management Service](sap-cloud-transport-management-service-8b4af2f.md "Enable the transport management for the SAP Cloud Transport Management service for SAP Cloud ALM. For general information about CTMS, see What Is SAP Cloud Transport Management.")

[Tips and Troubleshooting for Your Setups](tips-and-troubleshooting-for-your-setups-0fb29d9.md "Find information on how to fix issues.")

