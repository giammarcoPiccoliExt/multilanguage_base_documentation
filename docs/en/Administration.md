# Administration

The Administration feature is the starting point for using Movincloud.

The providers entered in this feature are used by the system to retrieve all the information it needs.

Within the feature it is possible to:

- Configure the cloud providers that can be used in the relevant Tenant.
- Configure the subsystem groups of the various providers.
- Configure the cloud SIEMs of the various providers.
- Configure the KeyVaults of the various providers.
- Configure the backup systems for the Backup and the Disaster & Recovery of the various providers.
- Configure the Confidential Computing of the various providers.
- Add several subsystems at once starting from a file.
- Organise the subsystems into projects.
- Manage the price list of the services provided.

### providers/subsystems

#### Subsystems list

To open the Administration feature, click on the menu icon at the top left and select the "Administration" entry

![Opening the Administration feature](assets/images/extract/media/image42.png)

At this point the user is inside the "Cloud Systems" page, where general information on the subsystems can be seen, for example the relevant provider and the creation date of the subsystem, with a tick if the system is of the On-Premise type and a status indicator that shows whether the subsystem is responding correctly.

The "Show" selector at the top right switches the list between the "Systems" and the "Subsystem groups", that is the containers of subsystems. By clicking on the "arrow" on the row of a group it is possible to see the subsystems it contains and their information

![Subsystems list](assets/images/extract/media/270125001.png)

A state is also available for each subsystem, represented by a coloured "led":

- Green: it works correctly in Movincloud "state: ok".
- Red: the subsystem can no longer be used by Movincloud "state: failed".

Movincloud periodically runs connection tests on all the configured subsystems; when a subsystem fails this check, the status of the subsystem is updated and all the information retrieval processes (costs, inventory, monitoring, security) are disabled.

This may happen, for example, when the secret or the passwords used to connect expire and have to be renewed.
By editing the subsystem it is possible to enter the new connection parameters to restore its correct behaviour, which is confirmed by the "OK" state

##### **Information on the subsystems' cron jobs**

During the day each tenant performs several operations to retrieve the information available for all the configured subsystems, so that the user can see all the data needed using Movincloud only.

To see the outcome of these operations, click on the row of the subsystem and, inside the modal, select the "Show discovery info" button

Besides the number of operations and their outcome, by scrolling down it is possible to see the list and the related details by clicking the "arrow" on the operation of interest.

![Information on the cron jobs](assets/images/extract/media/image55.png)

##### Viewing, editing and deleting a subsystem

To view the data of a Cloud Provider, inside the list, click on the "three dots" menu on the Cloud Provider of interest and click on "Show".

![Opening the Cloud Provider in view mode](assets/images/extract/media/image43.png)

On this page it is possible to view the configuration of the Provider

![Subsystem in view mode](assets/images/extract/media/image44.png)

If the provider is of the "ON-PREMISE" type, below the configuration a table is shown with the capacity available on the system and the list of the resources already present in the subsystem

![On-Premise machines list](assets/images/extract/media/image45.png)

To go back to the Cloud Providers page, click on the "Close" button at the bottom left.

To edit the data of a Cloud Provider, inside the list, click on the "three dots" menu on a Cloud Provider and click on "edit"

![Opening the Cloud Provider in edit mode](assets/images/extract/media/image46.png)

After doing this, the user is inside the page of the Cloud Provider in "edit" mode, the mode that allows the data to be changed.

To go back to the Cloud Providers page, click on the "Save" button at the bottom left.
At this point the user is inside the Cloud Providers page.

![Starting the deletion of a Cloud Provider](assets/images/extract/media/image47.png)

To delete a Cloud Provider, inside the list, click on the "three dots" menu on a Cloud Provider and click on "Delete"

![Confirming the deletion of the Cloud Provider](assets/images/extract/media/image48.png)

After doing this, a modal appears in which the "Remove" button has to be clicked

At this point the Cloud Provider is no longer in the list and the asset removal flow is started on the resource-manager.

##### **Cost model for the "On-Premise" providers**

To manage the costs of the resource usage for the "On-Premise" providers it is possible to define a cost model specific to each subsystem.

The cost model allows both the "provider" costs, that is the ones actually incurred, to be configured and, afterwards, a discount or markup percentage to be applied to the customer.

The providers that use this feature are:

- VMWare
- VCloud Director
- RedHat Edge
- OpenShift
- Kubernetes
- Proxmox

To edit the model, click the "three dots" button on a subsystem and select the "Cost Model" entry. The entry is available only for the providers listed above and only on the systems that do not belong to a subsystem group; for all the others the "Refresh Costs" entry described in the following paragraph is shown instead.

![Opening the cost model of the subsystem](assets/images/extract/media/image49.png)

On the page of the model there is a first general section where the following fields can be configured:

- Currency: the reference currency to be used for the subsystem.
- Discount/Surcharge: a discount or markup percentage to be applied to the customer costs.

![Cost model](assets/images/extract/media/270125002.png)

Clicking the "Add Rate" button then opens a modal in which, after choosing a metric (specific to the provider) and the related unit of measure to be used, the price to be applied to all the elements of the subsystem is entered; finally click the "Save" button to confirm the entry.

![Selecting the metric to be priced](assets/images/extract/media/image51.png)

To confirm the change to the model, after entering all the costs for every type of component available, click the "Apply" button at the bottom.

The cost model has versions: each version is valid from the day indicated in the "Valid from" field until the beginning of the next one, so that the costs of a past day stay calculated with the prices of that day. The initial version has no date and is valid from the beginning. The "Price list version" selector at the top allows the existing versions to be browsed, the "New version" button allows a new one to be created starting from a date, and "Delete version" allows one to be removed: the days it covered go back to using the previous version.

![Complete cost model](assets/images/extract/media/image52.png)

!!! info "Available metrics"

    The list of the metrics offered by "Add Rate" depends on the type of provider and the related descriptions are shown in the language selected in the portal: changing language changes the descriptions, not the metrics available.

    The model is identified by the provider/subsystem pair plus the version: two subsystems of the same provider have independent models.

##### **Manual cost update**

The user can run a manual cost update when needed; this asynchronous operation can be requested for a single subsystem or globally on the whole tenant, in which case it is automatically propagated to all the subsystems available.

To request the update of a single subsystem, click the "three dots" button on the row of the subsystem and select the "Refresh Costs" entry

![Manual cost update](assets/images/extract/media/image53.png)

Inside the modal the date range is entered for which the costs of the selected subsystem have to be downloaded and confirmed again; the range offered is the last month. The extraction dates do not always match the provider billing dates, so the range has to be chosen with some margin. After the confirmation it is possible to go to the "Cron jobs info" section to check the operations.

It is also possible to request the cost update for the whole tenant: by first clicking on the "hamburger menu" button available at the top right and selecting the "Refresh Costs" entry, the activity is spread over all the subsystems available on the page

![Cost update on the whole tenant](assets/images/extract/media/image54.png)

The modal is the same as the refresh on the single subsystem: the date range is entered and confirmed.

![Cost refresh configuration](assets/images/extract/media/20250604001.png)

!!! info "Request state and limits"

    Every request generates an extraction with its own state: requested, waiting for import, import in progress and finally completed, failed or interrupted.

    The simultaneous imports are limited (two in the default configuration): when requesting the update on many subsystems, the imports are run in a queue and not all together.

    For the subsystems that use a cost model the menu offers the "Cost Model" entry instead of "Refresh Costs": their costs come from the model and are not downloaded again from the provider.

##### **Agent configuration**

For the subsystems managed through an agent, the "Setup Agent" entry is available in the "three dots" menu of the row; the entry is shown only for the subsystems configured in agent mode and not included in a subsystem group, so it is not present in the groups view.

![Setup agent](assets/images/extract/media/AD01.png)

On the first opening the page asks for the version of the agent to be installed to be chosen, from which the configuration is generated. From here it is possible to download the configuration to be applied to the agent on the machine, to apply it to the subsystem or to remove it: before removing it the agent must already have been uninstalled from the subsystem.

In the parameters section the inventory update interval and the metrics collection interval are set, both expressed in seconds. The history reports the installations and the updates already performed, with the starting version and the applied one, while the monitoring shows the version in use, the state, the last update and the last contact of the agent.

![Agent configuration](assets/images/extract/media/AD02.png)

!!! info "Configuration constraints"

    - The chosen version must be one of those supported for the type of subsystem and the two intervals must be values greater than zero: with a null or negative interval the configuration is rejected.
    - The package can be downloaded only after the configuration has been saved. The package contains the connection information of the agent, so it has to be treated as confidential material.
    - For each subsystem there is only one active installation. As long as the installation exists it is not possible to remove the agent mode from the subsystem: the agent has to be uninstalled and the installation removed first.

##### Cost retrieval and calculation process

###### Structure of the cost retrieval

The cost retrieval process is performed by the "Abstraction Layer" module; this module is made of:

- An ABS sub-module called "layer" for each type of provider (for example "CMP-ABS-VMWare-layer")
- ABS Gateway: the sub-module that handles the communication and the normalisation of the information retrieved from the various Layers of the different providers and makes it available to the other modules of the Movincloud system.

The cost retrieval process is performed by a cron job, which is run once per provider, automatically during the night.

For the ON-Premise providers, usage values are generated automatically by Movincloud on the basis of the amount of resources available in the inventory, using the same "ABS" modules. Afterwards, as for the other providers, the usage values are used to calculate the costs through the cost model described in the Administration section.

In case of failure the process is scheduled again automatically up to 3 attempts. If the system cannot solve the problem automatically, manual action is required. It is also possible to request a manual cost update using the buttons available in the Administration section.

Below are the details specific to each type of subsystem

###### Customer cost retrieval and calculation for the *Azure* provider

**Retrieval modes:**

- **"standard" model**: through the REST APIs made available by Azure the ABS module requests the costs of the last 2 days, which are saved in the Movincloud database.
- **"Storage Account" model**: the ABS module retrieves a file that contains the cost extractions performed, broken down per subsystem, which are saved in the Movincloud database.
- **"Billing storage" model**: the ABS module retrieves a file that contains the extractions of all the subscriptions available in the "billing account"; the results are split per subsystem and saved in the database

**Cost calculation for a single resource:**

1. The ABS module sends the cost information and the information on the resource that generated it to the costs module.
2. The costs module checks the configuration of the subsystem to find the "aggregation type"; this parameter indicates which catalog to use ([RESOURCES](Catalog.md#risorse-e-relazioni-tra-risorse)
 or [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) in order to calculate the price correctly
3. The costs module checks whether the identifier of the resource (UUID) is present in the [Movincloud catalog](Catalog.md#gestione-elementi-di-catalogo-Movincloud); if it is, the system multiplies the usage by the catalog cost
4. If the resource is not in the catalog (so it does not fall into the previous step) Movincloud applies the discount/markup percentage configured [in the subsystem](#azure-parameters)

###### Customer cost retrieval and calculation for the *AWS* provider

- **"standard" model**: the ABS module queries the AWS Cost Explorer APIs to obtain the costs of the last 2 days, saving the data in the Movincloud database.
- **"ARN ROLE" model**: the ABS module assumes a specific IAM role ([ARN ROLE](#amazon-web-services-parameters)) to access the AWS billing data. The costs are extracted and broken down per subsystem, then saved in the Movincloud database.

**Cost calculation for a single resource:**

1. The ABS module sends the cost information and the information on the resource that generated it to the costs module.
2. The costs module checks the configuration of the subsystem to find the "aggregation type"; this parameter indicates which catalog to use ([RESOURCES](Catalog.md#risorse-e-relazioni-tra-risorse)
 or [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) in order to calculate the price correctly
3. The costs module checks whether the identifier of the resource (UUID) is present in the [Movincloud catalog](Catalog.md#gestione-elementi-di-catalogo-Movincloud); if it is, the system multiplies the usage by the catalog cost.
4. If the resource is not in the catalog (so it does not fall into the previous step) Movincloud applies the discount/markup percentage configured [in the subsystem](#amazon-web-services-parameters)

###### Customer cost retrieval and calculation for the *Google* provider

- **"standard" model**: the ABS module queries the Google Cloud Billing APIs to obtain the costs of the last 2 days, saving the data in the Movincloud database.
- **"Dataset Export" model**: the ABS module accesses the billing data exported from **BigQuery**. The costs are extracted, broken down per subsystem and saved in the Movincloud database.

**Cost calculation for a single resource:**

1. The ABS module sends the cost information and the information on the resource that generated it to the costs module.
2. The costs module checks the configuration of the subsystem to find the "aggregation type"; this parameter indicates which catalog to use ([RESOURCES](Catalog.md#risorse-e-relazioni-tra-risorse)
 or [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) in order to calculate the price correctly
3. If the "Cost from USD currency" field has been selected the system uses the price in USD (returned by the provider) for the calculation, to which a discount/markup percentage defined in the administration section is applied; otherwise the price already converted into EUR is used.
4. The costs module checks whether the identifier of the resource (UUID) is present in the [Movincloud catalog](Catalog.md#gestione-elementi-di-catalogo-Movincloud); if it is, the system multiplies the usage by the catalog cost.
5. If the resource is not in the catalog (so it does not fall into the previous step) Movincloud applies the discount/markup percentage configured [in the subsystem](#google-cloud-parameters)

###### Customer cost retrieval and calculation for the *Oracle, OracleExAcc, OracleOCI* providers

- **"standard" model**: the ABS module queries the ORACLE APIs to obtain the costs of the last 2 days, saving the data in the Movincloud database.

**Cost calculation for a single resource:**

1. The ABS module sends the cost information and the information on the resource that generated it to the costs module.
2. The costs module checks the configuration of the subsystem to find the "aggregation type"; this parameter indicates which catalog to use ([RESOURCES](Catalog.md#risorse-e-relazioni-tra-risorse)
 or [SKU](Catalog.md#risorse-e-relazioni-tra-sku)) in order to calculate the price correctly
3. The costs module checks whether the identifier of the resource (UUID) is present in the [Movincloud catalog](Catalog.md#gestione-elementi-di-catalogo-Movincloud); if it is, the system multiplies the usage by the catalog cost.
4. If the resource is not in the catalog (so it does not fall into the previous step) Movincloud applies the discount/markup percentage configured [in the subsystem](#oracle-parameters)

The "OracleExAcc" and "OracleOCI" types use the same OCI credentials as the "Oracle" type, but they do not have the aggregation parameter: for these two types step 2 does not apply (see [OracleExAcc parameters](#oracleexacc-parameters) and [OracleOCI parameters](#oracleoci-parameters)).

###### Customer cost retrieval and calculation for the *Kubernetes, OpenShift, VCloud Director, VMWare, RedHat Edge, Proxmox* providers

- *"standard" model*: the ABS module generates Usage data on a 24-hour basis for all the resources available in the inventory, since the providers are On-premise and the resources are all allocated to the customer.

**Cost calculation for a single resource:**

1. The ABS module sends the cost information and the information on the resource that generated it to the costs module.
2. Movincloud applies the discount/markup percentage configured [in the cost model](#cost-model-for-the-on-premise-providers)

#### Creating a new subsystem

To add a new subsystem to the portal, click on the "menu" available at the top right and select "Add Cloud Provider/Subsystem Group"

![Adding a new Cloud Provider](assets/images/extract/media/image56.png)

The user sees the basic data of the subsystem to be entered, explained below.

##### **Parameters shared between the providers**

Inside the creation page there are 3 fields:

- Name: the name that is shown for the subsystem.
- Type: the type of cloud provider the subsystem belongs to.
- Version: the version of the subsystem provider to be installed.

![General parameters of a subsystem](assets/images/extract/media/image57.png)

After selecting the type and the version of the system, the form is updated to show the parameters specific to the selected provider, since each of them handles authentication and resources in a different way.

All the providers require authentication, which can change depending on the system, in order to retrieve the assets.

This sensitive information, such as passwords or certificates, is stored securely on an infrastructure element dedicated to data security <https://www.vaultproject.io/>.

!!! info "How the credentials are stored"

    The credentials of the subsystems are not saved with the configuration, but in a dedicated document of the secrets management system; the configuration of the subsystem keeps only the reference. Every credential is indexed by the identifier of the subsystem, so that the secrets of the different subsystems and of the different tenants stay separate.

    For the tenants for which the management with their own key (BYOK) is active, the credentials are encrypted with the tenant key and kept in a separate document. Two aspects worth knowing:

    - the activation of the own key concerns the credentials written from that moment on: the ones already saved stay where they were until the subsystem is edited and saved again;
    - the removal of the tenant means the deletion of its key and of the related secrets.

##### Connection test and saving, shared between the providers

For all the subsystems 3 buttons are available at the bottom of the page

The "Close" button, which cancels the entry of a new subsystem.

The "Test Connection" button runs a connection test using the parameters entered; in case of errors the system returns an error message that reads "Error: Unauthorized system" and the button turns red, otherwise the button turns green and the subsystem can be saved using the "Save" button.

![Connection buttons](assets/images/extract/media/image58.png)

On saving, Movincloud asks the module that handles that type of provider to load into our bus (Kafka) all the items related to inventory, metrics, costs and security elements.

The same module then schedules the jobs for the periodic update of all the assets present.

After saving, a modal appears informing the user that a cloud provider cannot be deleted before 24 hours have passed. Click "OK" in the modal. After doing this, the user is inside the Cloud Providers page.

##### **Amazon Web Services parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the Amazon Web Services subsystem are listed in the table:

![Amazon Web Services configuration form](assets/images/extract/media/image59.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| AccessKey \* | string | The AWS access key is an alphanumeric string that identifies the AWS user. | ZYKZGVAKIS4YK5IXCAXB |
| SecretKey \* | password | The AWS secret access key is an alphanumeric string used to authenticate the AWS user | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| use A role | Boolean | Specifies the use of one or more administration roles for the authentication on one or more specific accounts of the provider organization | true |
| Arn Role (only if useArole is active) | string | Enter here the Arn id of the role associated with a specific account for the monitoring discovery phase and for the provisioning | arn:aws:iam:{accountID}:role/{roleName} |
| Audit Arn Role (only if useArole is active) | string | Enter here the Audit Arn id of the role associated with a specific account for the inventory discovery phase | arn:aws:iam:{accountID}:role/{roleName} |
| Aggregator Name | string | Enter here the name of the resource aggregator for the use of the AWS Config service supporting the inventory discovery phase | aws-{aggregatorName} |
| Cost Bucket Path | string | Enter here the path of the storage bucket of the cost queries | s3://{bucketPath} |
| Cost Export Dataset ID | string | Enter here the ID of the cost dataset on which the queries are run | {databaseName}.{tableName} |
| usageAggregation | Boolean | Indicates the aggregation type used for the cost calculation (true for the resources, false for the skus) | True |
| Rate Code Aggregation (only if useAggregation is false) | Boolean | Indicates whether the sku aggregation happens per sku ID or per rate code. | true |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no CMP relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

[Link to Compute Family](#compute-family)
[Link to Pool Confidential Services](#pool-confidential-services)

!!! info "Note on the dayCost field"

    The value entered in `dayCost` must be greater than zero: if it is left empty, or set to zero or to a negative value, the first retrieval considers the last 2 days. The maximum value accepted is 365 days.

!!! info "Configurations on the provider"
    1. S3 configuration
        - Go to **Amazon S3**.
        - Create or use a bucket for the CUR data.
        - Enable the **Bucket Versioning**.
    2. CUR definition
        - Go to **Billing and cost management**
        - Go to the Data Exports section
        - Configure a new CUR report as follows
            - Export details:
                - **Standard data export**: standard export format
                - **Export name**: name of the report
            - Data table content settings:
                - Select **CUR 2.0**
                - Select **Hourly** as the granularity
            - Data export delivery options
                - file format: **Parquet**
                - file versioning: **Overwrite existing data export file**
            - Data export storage settings
                - Point to the S3 bucket created at the beginning
                - Set the bucket path prefix to **data**
    3. Creation of the IAM role for Glue
        - Go to **IAM**.
        - Create a custom role for the management of Amazon Glue.
        - Assign the following policies:
            - `AWSGlueServiceRole` (standard AWS policy)
            - Custom policy for the access to the S3 bucket:
    ```json
    {
    "Version": "2012-10-17",
    "Statement": [
        {
        "Effect": "Allow",
        "Action": [
            "s3:GetObject",
            "s3:PutObject"
        ],
        "Resource": [
                "arn:aws:s3:::{bucketPath}/*"
        ]
        }
    ]
    }
    ```
    4. Glue database creation
        - Go to **AWS Glue**.
        - Create the database.
    5. Crawler configuration
        - Create a **crawler** in Glue:
            - Select the custom role created before.
            - Set the S3 path as `s3://{bucketPath}/data/`.
            - Set a **scheduling** (e.g. every hour: `0 * * * * *`).
    6. Use in Athena
        - After the first run of the crawler, the data is available in **Athena** for the queries.
        - ⚠️ *For past historical data, contact the AWS support.*
    ---
    1. AWS configuration and aggregators
        1. Initial configuration
            - Go to **AWS Config** and click on **Get started**.
            - Create an S3 bucket for the aggregated data.
            - Enable the override for resources of the **IAM** type and leave the remaining options at their default; AWS automatically creates the role needed.
        2. Config aggregator
            - Create a **resource aggregator** in the **Aggregators** section.
            - Include all the regions.
    ---
    1. IAM user creation
        - Go to **IAM** and then to the **Users** section
        - Create a new user or select an existing one.
        - Optional: enable the console access for the user created.

    2. Policies to be assigned to the user
        - `AmazonAthenaFullAccess`
        - `AmazonS3FullAccess`
        - `AWS_ConfigRole`
        - `AWSConfigUserAccess`
        - `AmazonEC2ReadOnlyAccess`
        - `CloudWatchReadOnlyAccess`
        - Add the following custom policy for the management of the CUR bucket
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "VisualEditor0",
          "Effect": "Allow",
          "Action": [ "s3:*" ],
          "Resource": [
            "arn:aws:s3:::{bucketPath}/",
            "arn:aws:s3:::{bucketPath}/*"
          ]
        }
      ]
    }
    ```
    3. Access Key
        - Generate the **Secret Credential**.
        - Save the **Access Key** and the **Secret Key** (they cannot be retrieved later).
        To enable the **role assumption** through STS for cross-account services (e.g. AWS Config), attach the following policy to the user created:
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": "sts:AssumeRole",
          "Resource": [
            "arn:aws:iam::{accountIamID}:role/{roleName}"
          ]
        }
      ]
    }
    ```

##### **Azure parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the Azure subsystem are listed in the table:

![Azure configuration form](assets/images/extract/media/image60.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| clientId **\*** | string | The unique ID of the client that connects to the Azure Cloud subsystem. This ID is used to identify the client and to authorise the access to the resources of the subsystem. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | The secret key of the client, used to authenticate the client with the Azure Cloud subsystem. The secret key must be kept secret and must not be shared with anyone. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | The ID of the Azure tenant the Azure Cloud subsystem belongs to. The tenant is an organizational entity in Azure that represents a company or an organization. | 884147733-ff13-4783-a765-834183773083 |
| subscriptionId \* | select | The ID of the Azure subscription used to access the Azure Cloud subsystem, to be chosen among those available for the client indicated | 884147733-ff13-4783-a765-834183773083 |
| usageAggregation | boolean | Indicates whether the "usage" aggregation is enabled for the subscription. When this tick is enabled the costs of the subsystem are grouped per Resource type | false |
| Storage account ID\*\* | String | Enter the path where the cost exports are performed | /subscriptions/{{subscription}}/resourceGroups/{{resourcegroup}}/providers/Microsoft.Storage/storageAccounts/{{storage account}} |
| Cost from Billing storage\*\* | boolean | Select this box to retrieve the costs in "billing Account" format | true |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

!!! warning "Variables for the cost calculation"

    The variables marked with \*\* are mutually exclusive: each one enables a different system for the cost calculation, so only one of them can be used. By enabling "Cost from Billing storage" the "Storage account ID" field is hidden and cleared, so they cannot both be set.
    Specifically it is possible to:

    - Use the "Storage account ID" field to retrieve the costs through the automatic extractions performed for each single subsystem (only if the storage belongs to the same tenant)
    - Use the "Cost from Billing storage" field to retrieve the costs at billing account level, that is using a single file for all the subscriptions available (the Contributor and Blob Contributor permissions are needed)
    - By leaving both the "Storage account ID" field and the "Cost from Billing storage" field empty, Movincloud retrieves the costs using the Azure APIs provided for the daily costs.

    This distinction is needed to prevent the Azure APIs from answering with a 429 error due to the large number of requests performed; moreover, to use the methods described above the Azure system must be configured correctly and the users entered must have all the permissions needed

##### **AzureStack parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the AzureStack subsystem are listed in the table:

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| clientId \* | string | The unique ID of the client that connects to the subsystem. This ID is used to identify the client and to authorise the access to the resources of the subsystem. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | The secret key of the client, used to authenticate the client with the subsystem. The secret key must be kept secret and must not be shared with anyone. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | The ID of the Azure tenant the subsystem belongs to | 884147733-ff13-4783-a765-834183773083 |
| url \* | string | The url of the AzureStack manager | <https://portal.azurestack.local> |
| armEndpoint \* | string | The ARM address the requests are sent to | <https://management.azurestack.local> |
| subscriptionId \* | select | The ID of the subscription used to access the subsystem, to be chosen among those available for the client indicated | 884147733-ff13-4783-a765-834183773083 |
| costClientId \* | string | The ID of the client used for the cost retrieval | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| costClientSecret \* | password | The secret key of the client used for the cost retrieval | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| costTenantId \* | string | The ID of the tenant used for the cost retrieval | 884147733-ff13-4783-a765-834183773083 |
| costSubscriptionId \* | select | The ID of the subscription the costs are retrieved from | 884147733-ff13-4783-a765-834183773083 |
| location \* | select | The region of the subsystem, to be chosen among those available | Roma |
| totalCPU \* | int | The total number of virtual CPUs of the subsystem | 128 |
| totalRAM \* | int | The total RAM of the subsystem, in MB | 262144 |
| totalStorage \* | int | The total disk space of the subsystem, in GB | 4096 |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

For the on Premise providers in particular, data on the capacity of the infrastructure is requested, so that Movincloud can perform preliminary calculations in several scenarios.

For example during the provisioning, so as not to exceed the maximum capacity allowed by the provider.

##### **AzureStack HCI parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the AzureStack HCI subsystem are listed in the table:

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| username \* | string | The username of the bridge machine | administrator |
| password \* | password | The password of the bridge machine | … |
| bridgeIp \* | string | The IP address of the bridge machine | 10.0.0.15 |
| clientId \* | string | The unique ID of the client that connects to the subsystem. This ID is used to identify the client and to authorise the access to the resources of the subsystem. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | The secret key of the client, used to authenticate the client with the subsystem. The secret key must be kept secret and must not be shared with anyone. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | The ID of the Azure tenant the subsystem belongs to | 884147733-ff13-4783-a765-834183773083 |
| subscriptionId \* | select | The ID of the subscription used to access the subsystem, to be chosen among those available for the client indicated | 884147733-ff13-4783-a765-834183773083 |
| location \* | select | The region of the subsystem, to be chosen among those available | Roma |
| totalCPU \* | int | The total number of virtual CPUs of the subsystem | 128 |
| totalRAM \* | int | The total RAM of the subsystem, in MB | 262144 |
| totalStorage \* | int | The total disk space of the subsystem, in GB | 4096 |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

For the on Premise providers in particular, data on the capacity of the infrastructure is requested, so that Movincloud can perform preliminary calculations in several scenarios.

For example during the provisioning, so as not to exceed the maximum capacity allowed by the provider.

##### **AzureStack Hybrid Cloud parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the AzureStack Hybrid cloud subsystem are listed in the table:

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| username \* | string | The username of the bridge machine | administrator |
| password \* | password | The password of the bridge machine | … |
| bridgeIp \* | string | The IP address of the bridge machine | 10.0.0.15 |
| needBridge | boolean | To be enabled if the bridge machine is not inside the cluster | false |
| clusterName | string | The name of the cluster on which to open the PowerShell session, needed if the bridge machine is not in the cluster | cluster01 |
| ncUri | string | The URI of the network controller | <https://nc.dominio.local> |
| totalCPU \* | int | The total number of virtual CPUs of the subsystem | 128 |
| totalRAM \* | int | The total RAM of the subsystem, in MB | 262144 |
| totalStorage \* | int | The total disk space of the subsystem, in GB | 4096 |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

For the on Premise providers in particular, data on the capacity of the infrastructure is requested, so that Movincloud can perform preliminary calculations in several scenarios.

For example during the provisioning, so as not to exceed the maximum capacity allowed by the provider.

##### RedHat Edge device parameters

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the RedHat Edge subsystem are listed in the table.

![Edge configuration form](assets/images/extract/media/image64.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| clientId \* | string | The id of the client generated by the service account on the provider portal | 104822473261100667392 |
| clientSecret \* | string | Secret of the client used for the connection | 82hg7ds1h0sds7392 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 10 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

!!! info "Configuration on the PROVIDER side"

    To add the system to Movincloud some configurations have to be performed on the provider portal.

    Specifically:

    - Create a service account
        1. Go to https://console.redhat.com
        2. At the top right click on the ⚙ Settings icon → Service Accounts → Create service account.
        3. Enter Name and Description ➜ Create.
        4. Copy the Client ID and the Client Secret straight away (the secret is not shown again).

    - assign the permissions
        1. Go to Settings → User Access → Groups
        2. Create a group that contains the following permissions/roles:

    | Service| Recommended role|
    |---------------------|------------------|
    | Edge Management (fleet, update)     | **Edge Management Administrator** or **User**      |
    | Image Builder                       | **Image Builder Administrator** or **User**        |
    | Insights Inventory (host read)      | **Insights Inventory Viewer**                     |

    - In the Service accounts tab of the group ➜ Add service account ➜ select the account just created
    - Rotation and revocation of the permissions
        1. Portal ➜ Service Accounts → menu (⋮)
        2. Select **Reset credentials** to regenerate the Client Secret only.
        3. Select **Delete service account** to dismiss the automation permanently.

    With this configuration the whole edge life cycle can be orchestrated safely – from the image generation to the update rollout – without ever using personal credentials.

##### Google Cloud parameters

Enabled features:

Catalog items retrieval

- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the Google Cloud subsystem are listed in the table; the "Service account" field can be entered either automatically or manually, as described in the paragraph.

![Google configuration form](assets/images/extract/media/image65.png)

The mandatory parameters are marked with \* (available at the bottom, below the section about the service account).

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| serviceAccount \* | object | Connection file generated by the Google console | service_account.json |
| discoveryProjectId \* | select | Identifier of the project the discovery is performed on, to be chosen among those of the service account | Theproject-547280 |
| costExportProjectId | string | Dataset id of the cost export service account, if the dataset is different from the ProjectID | test-customer.test_customer.gcp_billing_export_resource_v1_01527DF_51B683_EB2A9 |
| usageAggregation | boolean | Indicates whether the "usage" aggregation is enabled for the subscription. When this tick is enabled the costs of the subsystem are grouped per Resource type | false |
| Cost from USD currency | boolean | Indicates whether the final cost is calculated from the price in USD or in EUR | true |
| providerPriceDiscount \*\* (only if costInUSD is true) | integer | Enter here a discount/markup to be applied to the provider prices in USD for all the resources | 30 |
| catalogPriceDiscount \*\* | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | -5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

[Link to Compute Family](#compute-family)
[Link to Pool Confidential Services](#pool-confidential-services)
[Link to Services Description](#services-description)

!!! warning "Variables for the cost calculation"

    The variables marked with \*\* are used in a different way for the calculation of the "customer" cost, depending on the presence of the "Cost from USD currency" field.
    Specifically:

    - If the field is disabled, the value entered in "catalogPriceDiscount" is used as a percentage added to the price retrieved from the provider (or subtracted if the value is negative), as for the other providers
    - If the field is enabled, the value entered in "catalogPriceDiscount" and the value of "providerPriceDiscount" are used as a coefficient multiplied by the cost in USD retrieved from the provider

![Uploading the configuration file](assets/images/extract/media/image66.png)

By uploading the file the form is filled in automatically with the parameters needed, but they can also be entered manually (yellow box in the image), following the table; all the fields are mandatory:

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| Type | string | Enter the name of the type of authentication configured | service_account |
| project_id \* | string | Enter here the unique id of the project associated with the service account | Theproject-367810 |
| private_key_id \* | string | Enter here the unique id of the private key of the service account | 55cb5cf903ee93ea1e9c294a07e46e0af0633e6 |
| private_key \* | password | Contains the private key of the service account in PEM format. It is essential for the authentication of the service account to the Google Cloud APIs | -----BEGIN PRIVATE KEY-----MIIJQgIBADANB… |
| client_email \* | string | The unique e-mail address of the service account. It is used to identify the service account when it authenticates to the Google Cloud APIs | <user@dominio.com> |
| client_id \* | string | The client ID of the service account. It is a unique identifier used to identify the service account in Google Cloud | 104822473261100667392 |
| auth_uri \* | string | The URI used for the authentication of the service account to the Google Cloud APIs | <https://accounts.google.com/o/oauth2/auth> |
| token_uri \* | string | The URI used to obtain an access token for the service account | <https://oauth2.googleapis.com/token> |
| auth_provider_x509_cert_url\* | string | The URL of the X.509 certificate used for the authentication of the service account | <https://www.googleapis.com/oauth2/v1/certs> |
| client_x509_cert_url \* | string | The URL of the X.509 certificate in the client | <https://www.googleapis.com/robot/v1/metadata/f543/myserviceaccount%40projectName.gserviceaccount.com> |

!!! info "Configuration on the provider"

    1. Access to the GCP Console
        - Go to https://console.cloud.google.com/
        - Log in with your Google Cloud account.
    2. Create or identify the Service Account (SA)
    From the console, select at the top the project in which the service account has to be added (or is already present)
    From the console, to create the service account, go to IAM and admin > Service accounts.
        Click on Create service account.
        Assign an id (e.g. my-service-account), a name and a description and then Create.
        On the service account page, go to the Keys section
        Click on Add key and select Create new key
        Choose the json format and click on Create
        Download the JSON file and keep it in a safe place.
    3. Associate the permissions with the Service Account

        On the same service accounts page, find the account just created and click on its name.
        Go to the Permissions section and, in the table at the bottom, on the row of the service account, click on Edit principal in the Inheritance column.
        In the pop-up menu, select the roles appropriate for the service account. Below is the minimum list of roles for Movincloud:
            - App Engine Admin
            - BigQuery Data Transfer Service Agent
            - Cloud OS Config Service Agent
            - Compute Admin
            - Kubernetes Engine Service Agent
            - OS Inventroy Viewer
            - Security Centre Service Agent
        Click on Save and add the permissions to the service account.

    4. Enabling the Service APIs

        Go back to the console home
        Select at the top the project in which the service account is present
        Go to APIs and services
        At the top click on + Enable APIs and services
        Search the API services to be enabled in the search bar and click on their name
        Once inside the API service, select Enable to enable it; below are the API services for Movincloud:
            - Cloud Monitoring API
            - Compute Engine API
            - Cloud Asset API
            - BigQuery API
            - Cloud Resource Manager API
            - OS Config API
            - Security Command Center API
            - Cloud Billing API
            - Service Usage API
            - Cloud Dataplex API

    5. Cost dataset

        If the cost dataset is located in a service account different from the one to be integrated, enter in the Cost Export Dataset ID text box (in the subsystem creation form available in the Movincloud administration) the full connection string to the related dataset (e.g. projectId.datasetName.tableName)

##### Kubernetes parameters

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the Kubernetes subsystem are listed in the table

![Kubernetes configuration form](assets/images/extract/media/image67.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| Certificate authority data \* | string | Enter the data of the certificate used by the user used for the connection | Sgeijesf90434n7u3h97ef |
| Kubernetes API server URI \* | string | Enter the URL of the server to connect to | <https://www.google.com/infos> |
| Authentication method \* | string | The authentication method to be used: token or certificate. The fields required below depend on this choice | token |
| User certificate Data \* | String | Only for the certificate authentication. Enter the certificate of the user used for the connection | ---begin private key--- fnbsujffsfoije … |
| User key Data \* | String | Only for the certificate authentication. Enter the key of the user used for the connection | Sf8j9jts4ewht7h3wfwj908w |
| User token \* | String | Only for the token authentication. Secret token of the user used for the connection to the provider | Sf8eufce9sfber4543jh8ddsfh89r43 |
| User name \* | String | Enter the username used for the authentication | administrator |
| Label selector | string | Enter here a selector to filter the resources retrieved by Movincloud, in the key=value format | Name=rossi |
| Discover all namespaces | boolean | If active, all the namespaces of the cluster are retrieved (it requires the permission to list them); if off, only the namespaces indicated are used | false |
| Namespaces Selector (used only if "Discover all namespaces" is off) | chips | Enter here the list of the namespaces the resources have to be retrieved from | demo,infos,production |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

!!! info "Configuration on the provider"

    the standard authentication method is through the parameters contained in the kubeconfig file.
    The kubeconfig defines:
        API server endpoint (server)
        Authentication method (client certificates, token, oidc, etc.)
        Default namespace
        Context
    Authentication:
        Through client certificates (client-certificate-data and client-key-data)

        Or through a token (token in the context of the user)

    Minimal kubeconfig example:

    apiVersion: v1
    kind: Config
    clusters:
    - cluster:
        certificate-authority-data: <ca-data>
        server: https://<api-server>
    name: my-cluster
    contexts:
    - context:
        cluster: my-cluster
        user: my-user
    name: my-context
    current-context: my-context
    users:
    - name: my-user
    user:
        token: <token>

##### **OpenShift parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the OpenShift subsystem are listed in the table:

![OpenShift configuration form](assets/images/extract/media/image68.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| Username **\*** | string | The username of the OpenShift user used for the connection to the provider | nome.cognome@mail.com |
| Password \* | password | The password of the client, used to authenticate the client with the subsystem. The secret key must be kept secret and must not be shared with anyone. | np6KcXmbqfMGQLOEzfMt |
| API server port \* | integer | The port the OpenShift APIs listen on | 8090 |
| API url \* | string | The OpenShift url the requests are sent to | www.google.com |
| Label selector | string | Enter here a selector to filter the resources retrieved by Movincloud, in the key=value format | Name=rossi |
| discover all Namespaces | boolean | If the user has administrator permissions on all the OpenShift "projects", all the namespaces are retrieved| false |
| Namespace selector (used only if "discover all namespaces" is off) | selection | If the user has visibility on a limited number of namespaces, the list of the namespaces allowed has to be entered here | demo,infos,production |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

!!! warning "User authorisations"

    If the "Discover all namespaces" field is left selected, the user must have the administration permissions on **ALL** the namespaces, otherwise the system cannot be added.

    This distinction is needed because the OpenShift system automatically blocks the requests that are not authorised correctly.

!!! info "Configuration on the provider"

    To connect an OpenShift cluster system it is enough to have a personal or impersonal user with adequate privileges (e.g. cluster-admin, or in any case sufficient for the intended use) on the cluster.

    Authentication:

        Username and Password

    Notes:

        In OpenShift it is very common to use ServiceAccounts created on purpose, with the related RoleBinding or ClusterRoleBinding.

        The users can be both human (personal) and technical (impersonal).

##### Proxmox parameters

Enabled features:

- Inventory items retrieval
- Resource costs retrieval

The Proxmox subsystem is connected by entering the endpoint of the server and the access credentials. The total capacity of the subsystem — virtual CPUs, RAM in GB and disk space in GB — also has to be entered, because Proxmox is an on-premise system and the capacity cannot be derived from the provider. The form is completed by the port of the endpoint, the location and the id of the work order to be associated with the subsystem.

The only always mandatory field is the agent mode. When the agent mode is not active, however, all the other connection data becomes mandatory: endpoint, user and password, Token ID and Token Secret and the three total capacities.

Three ticks govern the behaviour of the subsystem:

- The agent mode means that the subsystem is managed through an agent; only in this case does the "Setup Agent" entry described above appear in the "three dots" menu of the row.
- One tick means that the Proxmox VE APIs have to be used.
- The console mode hides most of the infrastructure details from the user.

![Proxmox configuration form](assets/images/extract/media/AD03.png)

##### **Oracle parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Resource costs retrieval
- Security information retrieval

The parameters specific to the Oracle subsystem are listed in the table:

![Oracle configuration form](assets/images/extract/media/image69.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| username \* | string | The user name used for the authentication with OCI. | ocid5.user.oc77.aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| fingerprint \* | string | it is a unique value that identifies the device, used for the authentication with OCI. | 6a:f4:6e:9a:73:95:27:d5:64:8d11:a3:f5:0e:fb:f4: |
| tenantId | string | The ID of the OCI tenant to connect to | ocid5.tenancy.oc77...aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| region \* | string | The region is the specific geographical location where the OCI resources are. | eu-dcc-rome-1 |
| realm | string | The name of the logical container that groups the OCI resources and the related costs. | personal-realm.it |
| keyFile \* | password | a PEM file that contains the public and private key used for the authentication. | " -----BEGIN PRIVATE KEY-----MIIJQgIBADANB…" |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | -10 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

!!! info "Ocid Tenant"

    In the form the "Ocid Tenant" (`tenantId`) is not marked as mandatory, but it has to be entered anyway: without it the connection test does not succeed. The same applies to the "OracleExAcc" and "OracleOCI" types, which share the same form.

!!! info "Configuration on the provider"

    Procedure to create the parameters for an external integration in Oracle Cloud Infrastructure (OCI):
    1. Access to the OCI Console

        Go to https://cloud.oracle.com/
        Log in with your Oracle Cloud account.

    2. Create or identify the IAM User

        In the main menu of the console, go to Identity & Security > Users.
        Select an existing user or create a new user for the integration:
            Click on Create User if you have to create one.
            Assign a name and an email.
            Save.

    3. Associate a group with adequate permissions with the user

        After creating the user, it has to be associated with a group that has the permissions for the resources to be managed through the API.
        Go to Identity > Groups.
        Select a group (e.g. Administrators or create a custom group).
        Click on Add User to Group and add the user just created.

    4. Generate the API key (Key File)

        Go back to the user page (Identity > Users > select the user).
        Go to the API Keys tab.
        Click on Add API Key.
        There are two options:
            Upload an existing public key (public RSA).
            Or generate a new public and private key from the console (download the private key).
        Select "Generate API Key Pair" to generate the key locally:
            Download the private key (.pem) and save it securely (it is your Key File).
            The public key is associated with the user automatically.

    5. Obtain the parameters required

        Ocid User (User OCID):
            Go to Identity > Users > select the user.
            The user OCID is on the user page (format ocid1.user.oc1..aaaaaaa...).
        Fingerprint:
            It is the fingerprint of the API public key that has been added (shown in the API Keys section).
        Ocid Tenant (Tenant OCID / main Compartment OCID):
            Go to Identity > Tenancy (click on the tenancy name at the top left).
            The tenancy OCID is there (it is the main tenant, e.g. ocid1.tenancy.oc1..aaaaaaa...).
        Region:
            Choose the region of your OCI (e.g. eu-frankfurt-1, us-ashburn-1, etc).
            It is at the top right of the console or in Governance & Administration > Regions.
        Realm:
            It is usually oc1 for most of the public OCI tenants. It can be checked in the documentation or from the CLI if needed.

    Summary of the parameters and where to find them

    
    Parameter    Where to find it / how to obtain it
    Ocid User    Identity > Users > select the user > OCID
    Fingerprint    Identity > Users > API Keys > fingerprint
    Ocid Tenant    Identity > Tenancy > OCID
    Region    At the top right of the console (e.g. eu-frankfurt-1)
    Realm    Generally oc1 (standard OCI realm)
    Key File    Private key .pem generated when the API Key was created

##### OracleExAcc parameters

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Resource costs retrieval
- Security information retrieval

The parameters specific to the OracleExAcc subsystem are the same as those of the "Oracle" type and are listed in the table:

![OracleExAcc configuration form](assets/images/extract/media/image70.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| username \* | string | The user name used for the authentication with OCI. | ocid5.user.oc77.aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| fingerprint \* | string | it is a unique value that identifies the device, used for the authentication with OCI. | 6a:f4:6e:9a:73:95:27:d5:64:8d11:a3:f5:0e:fb:f4: |
| tenantId | string | The ID of the OCI tenant to connect to | ocid5.tenancy.oc77...aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| region \* | string | The region is the specific geographical location where the OCI resources are. | eu-dcc-rome-1 |
| realm | string | The name of the logical container that groups the OCI resources and the related costs. | personal-realm.it |
| keyFile \* | password | a PEM file that contains the public and private key used for the authentication. | " -----BEGIN PRIVATE KEY-----MIIJQgIBADANB…" |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | -10 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

##### OracleOCI parameters

The parameters of the OracleOCI subsystem are the same as those of the "Oracle" type: the form is identical, including the "realm" parameter and the fields marked as mandatory.

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| username \* | string | The user name used for the authentication with OCI. | ocid5.user.oc77.aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| fingerprint \* | string | it is a unique value that identifies the device, used for the authentication with OCI. | 6a:f4:6e:9a:73:95:27:d5:64:8d11:a3:f5:0e:fb:f4: |
| tenantId | string | The ID of the OCI tenant to connect to | ocid5.tenancy.oc77...aaabnbthaj6pnvsb2gqnaaaaait3mqzekefmlhwkige2wxna6hfaj3f6njma |
| region \* | string | The region is the specific geographical location where the OCI resources are. | eu-dcc-rome-1 |
| realm | string | The name of the logical container that groups the OCI resources and the related costs. | personal-realm.it |
| keyFile \* | password | a PEM file that contains the public and private key used for the authentication. | " -----BEGIN PRIVATE KEY-----MIIJQgIBADANB…" |
| catalogPriceDiscount | number | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | -10 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | integer | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem (maximum 365, 2 as the default value) | 15 |

##### **VCloud parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval

The parameters specific to the VCloudDirector subsystem are listed in the table

![VCloudDirector configuration form](assets/images/extract/media/image71.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| url \* | string | the address of the VCloudDirector server to connect to | <https://url.westeurope.com/tenant/org-zzg-435832> |
| tenantId \* | string | The tenant ID of the VCloudDirector is the unique identifier of the tenant to connect to. | org-zzg-435832 |
| Use providerPermission | boolean | To be enabled if the user has all the authorisations at provider level; if it is not enabled, not all the information is retrieved but only that of the organizations allowed | true |
| token \* | password | The authentication token for the VCloudDirector is a secret string used to authenticate the user with the VCloudDirector | aesZo6LextKTQx92VoRpyzaesZo6LextKT |
| Location | string | Enter the geographical location of the system | OnPremise |
| Total VCPU Capacity | int | The total number of virtual CPUs of the subsystem | 128 |
| Total RAM Capacity (MB) | int | The total RAM of the subsystem, in MB | 262144 |
| Total Storage Size Capacity (GB) | int | The total storage space of the subsystem, in GB | 4096 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

##### **VMWare parameters**

Enabled features:

- Catalog items retrieval
- Inventory items retrieval
- Usage metrics retrieval
- Resource costs retrieval
- Security information retrieval
- Resource provisioning
- Service provisioning
- Complex blueprint provisioning

The parameters specific to the VMWare subsystem are listed in the table:

![VMWare configuration form](assets/images/extract/media/image72.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| username \* | string | The user name used to access the vCenter | administrator@vsphere.local |
| password \* | password | The password used to access the vCenter | … |
| url \* | string | The url of the vCenter to connect to | <https://vcenter.dominio.local> |
| Location | string | The location of the on-premise subsystem, to be chosen among those available | Roma |
| Total VCPU Capacity \* | int | The total number of virtual CPUs of the subsystem | 128 |
| Total RAM Capacity (MB) \* | int | The total RAM of the subsystem, in MB | 262144 |
| Total Storage Size Capacity (GB) \* | int | The total storage space of the subsystem, in GB | 4096 |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| Tags | string | The tags used for the multitenancy of the subsystem | ambiente=produzione |

!!! info "Tags and vCenter version"

    The "Tags" field is mandatory only for the subsystems of version 7.0.0, where it is used by the multitenancy; from version 8.0.2 it is optional. On the default tenant the field is not shown.

For the on Premise providers in particular, data on the capacity of the infrastructure is requested, so that Movincloud can perform preliminary calculations in several scenarios.

For example during the provisioning, so as not to exceed the maximum capacity allowed by the provider.

#### Subsystem groups

##### Azure subsystem group

To let Movincloud take advantage of all the possibilities offered by the "Azure" provider, the option to configure subsystem groups has been added

While creating a provider, by selecting the "Azure" type it is possible to see a field exclusive to this provider:

- A confirmation box to tell Movincloud whether the provider being added is a subsystem group.

![Azure subsystem group option](assets/images/extract/media/image73.png)

The parameters specific to the Azure subsystem are listed in the following table:

![Azure subsystem group configuration form](assets/images/extract/media/image74.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| clientId **\*** | string | The unique ID of the client that connects to the Azure Cloud subsystem. This ID is used to identify the client and to authorise the access to the resources of the subsystem. | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| clientSecret \* | password | The secret key of the client, used to authenticate the client with the Azure Cloud subsystem. The secret key must be kept secret and must not be shared with anyone. | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| tenantId \* | string | The ID of the Azure tenant the Azure Cloud subsystem belongs to. The tenant is an organizational entity in Azure that represents a company or an organization. | 884147733-ff13-4783-a765-834183773083 |
| Storage account ID | string | The ID of the storage account the exported costs are read from | mystorageaccount |
| Cost from Billing storage | boolean | To be enabled if the costs are read from the billing storage | false |
| usageAggregation | boolean | Indicates whether the "usage" aggregation is enabled for the subscription. When this tick is enabled the costs of the subsystem are grouped per Resource type | false |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | 5 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

##### Google Cloud subsystem group

To let Movincloud take advantage of all the possibilities offered by the "Google Cloud" provider, the option to configure subsystem groups has been added, together with the option to import the file generated by the provider console in order to make the entry easier.

While creating a provider, by selecting the "Google Cloud" type it is possible to see 2 fields exclusive to this provider:

1. A confirmation box to tell Movincloud whether the provider being added is a subsystem group.
2. A box in which, by clicking inside it, the "JSON" file exported directly from the Google console can be selected through the windows file selection window.

![Parameters specific to Google Cloud](assets/images/extract/media/image75.png)

The parameters specific to the Google subsystem group are listed in the table:

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| serviceAccount | object | Connection file generated by the Google console | service_account.json |
| costExportProjectId | string | Enter the id of the dataset to be used for the retrieval of the information | Projectid.dataset.table |
| usageAggregation | boolean | Indicates whether the "usage" aggregation is enabled for the subscription. When this tick is enabled the costs of the subsystem are grouped per Resource type | false |
| Cost from USD currency | Boolean | Indicates whether the final cost is calculated from the price in USD or in EUR | true |
| providerPriceDiscount (only if costInUSD is true) | integer | Enter here a discount/markup to be applied to the provider prices in USD for all the resources | 30 |
| generateByCMP | Boolean | Indicates whether to retrieve the costs of all the projects of the billing account or only those of the current project | true |
| catalogPriceDiscount | integer | Enter here a discount/markup to be applied to the catalog prices for all the resources that have no Movincloud relation | -20 |
| odlID | string | Enter here the id of the work order that is associated with the subsystem and added as a tag on all the resources of the subsystem | ODL001 |
| dayCost | int | Enter the number of days before the creation date for which the costs have to be retrieved on the first start of the subsystem | 15 |

!!! warning "Mandatory enablements"

    The following services must be enabled on the service account used:

    - bigquery.googleapis.com
    - cloudresourcemanager.googleapis.com
    - cloudasset.googleapis.com
    - cloudbilling.googleapis.com
    - compute.googleapis.com
    - container.googleapis.com
    - monitoring.googleapis.com

The "ServiceAccount" field can be filled in automatically by uploading the file or manually by entering the fields available in the form.

Once a subsystem group has been configured it is shown both in the cloud providers list and in the groups page.

![Subsystem groups view](assets/images/extract/media/image76.png)

From the "Cloud System" page of the "Administration" module, move the "Show" selector to "Subsystem groups", where the list of the groups configured in the tenant is shown.

Inside the page it is possible to perform the same view, edit and delete operations on the groups as on the "Cloud Provider" page.

![Opening the subsystem groups](assets/images/extract/media/image77.png)

By opening a subsystem group in "View" mode and scrolling down the page it is possible to see the list of the subsystems present in the provider and the related status information:

- In green, a subsystem configured correctly in the provider, which Movincloud adds to the system automatically and which is visible in the "Cloud Providers" section and in all the Movincloud features.
- In red, a subsystem configured incorrectly which, after the appropriate changes from the "Google Cloud" console, can be accepted by Movincloud.

![Subsystems view of the group](assets/images/extract/media/image78.png)

### SIEM

The user can create a provider of the SIEM type by selecting the entry dedicated to the SIEMs in the menu of the "Administration" feature. From the "Cloud SIEMs" page, at the top right, click on the hamburger menu and then click on "Attach a SIEM"

![Creating a SIEM cloud provider](assets/images/extract/media/image79.png)

Inside the "Add SIEM" page, fill in the name and select the type in the "General properties" section; the only type available is "SENTINEL". After doing this, fill in all the fields of the "SIEM's properties" section, all mandatory, following the table:

![Filling in the form for the creation of a SIEM provider](assets/images/extract/media/image80.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| clientId \* | string | Unique identifier of the SIEM to connect to, provided by the SIEM when the application was registered | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| clientSecret \* | password | The secret to be used for the connection, provided by the SIEM when the application was registered | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| resourceGroup \* | string | The Azure resource group the SIEM is hosted in | myGroup |
| subscriptionId \* | string | The ID of the Azure subscription associated with the SIEM | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| tenantId \* | string | The ID of the Azure tenant associated with the SIEM | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| workspaceID\* | string | The ID of the Log Analytics workspace associated with the SIEM | 1b16698f-2df5-ed44-86b9ed-4b42c 1fe7ad9 |
| workspaceName\* | string | The name of the Log Analytics workspace associated with the SIEM | theWorkspaceName |

Finally, at the bottom right, click on the "Save" button. After that, a popup appears at the bottom confirming the creation of the SIEM and the user is redirected to the SIEMs list.

#### Viewing, editing and deleting

To view a SIEM, on the row of the SIEM, click on the "three dots" menu and then click on "Show". At this point the user is inside the "Show SIEM" page, where the data can be viewed but not changed. After viewing the data, click on the "Close" button at the bottom right.
After this, the user is inside the SIEMs list.

![Opening the SIEM in view mode](assets/images/extract/media/image81.png)

![SIEM in view mode](assets/images/extract/media/image82.png)

To edit a SIEM, on the row of the SIEM, click on the "three dots" menu and then click on "Edit". At this point the user is inside the "Edit SIEM" page, where the fields can be changed.

After changing the fields of interest, click on the "Update" button at the bottom right. After doing this, a popup appears at the bottom confirming the change to the SIEM and the user is inside the SIEMs list.

![Opening the SIEM in edit mode](assets/images/extract/media/image83.png)

![SIEM in edit mode](assets/images/extract/media/image85.png)

To delete a SIEM, on the row of the SIEM, click on the "three dots" menu and then click on "Delete". At this point a modal appears in which the "Remove" button has to be clicked. After this, the SIEM is no longer in the list.

![Option to delete a SIEM "Delete"](assets/images/extract/media/image86.png)

![Confirmation to delete a SIEM](assets/images/extract/media/image87.png)

### Secrets Managers

The user can create a secret manager by selecting the entry dedicated to the Secrets Managers in the menu of the "Administration" feature.

From the "Secrets Managers list" page, at the top right, click on the hamburger menu and then click on "Add a Secrets Manager"
![Adding a new Secret Manager](assets/images/extract/media/image88.png)

Here is an example of the form when adding a Secret manager from a provider of the Azure type (which can be selected from the "Type" dropdown at the top of the page).

After entering all the parameters required, click the "Save" button at the bottom to complete the entry; the user is then redirected to the "Secret manager" list, where the component just created can be seen.

!!! info "What Movincloud retrieves from the secret manager"

    Movincloud collects the inventory of the items managed by the secret manager — secrets, keys, certificates and disk encryption sets — making them available in the security features. The metadata of the items is collected, not the values of the secrets.

#### Azure key vault

The parameters specific to an Azure key vault are listed in the table:

![Azure key vault configuration form](assets/images/extract/media/image89.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| clientId \* | string | Unique identifier of the key vault | 09f8985-9f89d0-4623-98982-5a510fd3d2 |
| clientSecret \* | password | A secret key used to authenticate the application with the Key Vault | np6Kc\_.xwsvhR8Q~rP05fCqYNXmbqfMGQLOEzfMt |
| resourceGroup \* | string | The Azure resource group the Key Vault is hosted in | resoruceGroupName |
| subscriptionId \* | string | The ID of the Azure subscription associated with the Key Vault | 09f8985-9f89d0-4623-98982-5a510fd3d2 |
| tenantId \* | string | The ID of the Azure tenant associated with the Key Vault | 09f8985-9f89d0-4623-98982-5a510fd3d2 |
| privateUrl \* | string | Private URL to access the key Vault | <https://vault.azure.net/vault> |

#### Google Secret Manager

The parameters specific to the Google Secret Manager are listed in the following table:

![Google Secret Manager configuration form](assets/images/extract/media/image90.png)

The mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| kmsProjectId **\*** | string | the ID of the Google Cloud Platform (GCP) project associated with the Google Cloud Key Management Service (KMS). | 5a85c16c6ad-49db-a58e-e209-ee11f53d6c6b |
| serviceAccount \* | object | Connection file generated by the Google console | service_account.json |

The parameters contained in the "service_account.json" file can be entered manually in the form shown if it is not to be uploaded; all the parameters are mandatory:

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| Type | string | Enter the name of the type of authentication configured | service_account |
| project_id \* | string | Enter here the unique id of the project associated with the service account | Theproject-367810 |
| private_key_id \* | string | Enter here the unique id of the private key of the service account | 55cb5cf903ee93ea1e9c294a07e46e0af0633e6 |
| private_key \* | password | Contains the private key of the service account in PEM format. It is essential for the authentication of the service account to the Google Cloud APIs | -----BEGIN PRIVATE KEY-----MIIJQgIBADANB… |
| client_email \* | string | The unique email address of the service account. It is used to identify the service account when it authenticates to the Google Cloud APIs | <user@dominio.com> |
| client_id \* | string | The client ID of the service account. It is a unique identifier used to identify the service account in Google Cloud | 104822473261100667392 |
| auth_uri \* | string | The URI used for the authentication of the service account to the Google Cloud APIs | <https://accounts.google.com/o/oauth2/auth> |
| token_uri \* | string | The URI used to obtain an access token for the service account | <https://oauth2.googleapis.com/token> |
| auth_provider_x509_cert_url\* | string | The URL of the X.509 certificate used for the authentication of the service account | <https://www.googleapis.com/oauth2/v1/certs> |
| client_x509_cert_url \* | string | The URL of the X.509 certificate in the client | <https://www.googleapis.com/robot/v1/metadata/f543/myserviceaccount%40projectName.gserviceaccount.com> |

#### Viewing, editing and deleting a system

The data of a Secret manager can be viewed, inside the list, by clicking on the "three dots" menu on a manager and then on "Show".

![Opening the manager in view mode](assets/images/extract/media/image91.png)

On this page it is possible to view the configuration of the Provider.

![manager in view mode](assets/images/extract/media/image92.png)

To go back to the Secret manager page, click on the "Close" button at the bottom left.

At this point the user is inside the Secret manager page.

To edit the data of a Secret manager inside the list, click on the "three dots" menu on a Cloud Provider and click on "Edit".

![Opening the manager in edit mode](assets/images/extract/media/image93.png)

After doing this, the user is inside the page of the Cloud Provider in edit mode, where the data can be changed. To go back to the Cloud Providers page, click on the "Save" button at the bottom left. At this point the user is inside the Cloud Providers page.

To delete a "Secret manager", inside the list, click on the "three dots" menu on a Secret manager and click on "Delete".
![Starting the deletion of a Secret manager](assets/images/extract/media/image94.png)

After doing this, a modal appears in which the "Remove" button has to be clicked
![Confirming the deletion of the Secret manager](assets/images/extract/media/image95.png)

At this point the Secret manager is no longer in the list and the asset removal flow is started on the resource-manager.

### Backup

The user can add a connection with a backup system to Movincloud, so that the information about the backups and the operations performed can then be retrieved and displayed.

To open this feature, select the entry dedicated to the backup systems in the menu of the "Administration" feature.

This opens the "Backup Systems' list" page, which contains the list of all the backup systems configured; by clicking on the menu on the right and selecting "Add Backup System" a new one can be added

![Opening the backup systems](assets/images/extract/media/image96.png)

On this page a name is assigned to the backup system and its type is chosen. For the "CommVault" type the connection parameters are the private IP, the user name and the password; for the "PSN CommVault" type the port, the database and the table name are added. After entering them it is possible to click the "Test Connection" button to confirm that the data has been entered correctly and then confirm the entry with the "Save" button.

![Creating the connection to a backup system](assets/images/extract/media/image97.png)

### Confidential computing

In the Confidential Computing section the user can add a connection to a "Remote Attestation" service to Movincloud, in order to check and display the information about the confidentiality state of the machines managed by the service

To open this feature, select the "Confidential Computing" entry in the menu of the "Administration" feature.

This opens the page that contains the list of all the "Remote attestation" services configured; by clicking on the menu on the right a new connection can be added.

![Opening Confidential Computing](assets/images/extract/media/image98.png)

On this page, after entering the name to be assigned to the service and the connection parameters (url of the remote attestation server, user and password), it is possible to click the "Test Connection" button to confirm that the data has been entered correctly and then confirm the entry with the "Save" button.

![Creating the connection to a "Remote Attestation" service](assets/images/extract/media/image99.png)

### Projects

The "Projects" section allows the subsystems to be organised into a tree of nodes, in order to represent the structure the resources of the tenant are divided into.

![Opening "Projects"](assets/images/extract/media/AD04.png)

The tree starts from the tenant and uses three types of node: folder, project and subsystem. The composition rules are:

- Folders and projects can be added to the tenant.
- Other folders and other projects can be added to a folder.
- Only the subsystems already configured in the "Cloud Systems" section can be added to a project.

The field at the top filters the tree by name. By clicking on the "three dots" menu of a node it is possible to add a child node, to view it, to edit it and to delete it: adding and editing are not available on the subsystems, because they depend on the configuration of the subsystem, and the node of the tenant can neither be deleted nor edited. After the creation the node may take a few seconds before appearing in the tree.

![Menu of a project](assets/images/extract/media/AD05.png)

!!! info "What the projects tree is for"

    The tree is not just a representation: the permissions assigned on its nodes determine which subsystems a user sees in the other Movincloud features (inventory, costs, security). Assigning a user to a project therefore means giving them visibility on the subsystems contained in that project, while a permission on a node does not extend either to the nodes above it or to the ones at the same level.

    When a node is created, the user who created it receives the permission on that node, without propagation to the nodes below: the other users, and the child nodes added later, require explicit assignments.
