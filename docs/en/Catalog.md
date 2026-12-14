# Catalog

The Catalog section has three main features:

- Showing the list of installable assets collected from the providers, with their prices and the regions they can be associated with.
- Allowing the tenant administrator to define the items that will later be used for provisioning.
- Allowing the tenant administrator to define the items that will later be used inside the simulations of the What If module.

The collected prices, besides being visible inside the asset detail, are used for the What If scenarios and for cost
calculation.

To reach the Catalog feature, in the left side menu click on the "Catalog" entry: the menu expands and shows the pages of the module.

![Accessing Catalog](assets/images/extract/media/image149.png)

At this point the user is inside the "Resources" page.

The feature can be split into 3 sections in order to describe its behaviour:

- Movincloud catalog items (yellow box in the image).
- Provider catalog items (green box in the image).
- Movincloud catalog services, reports and blueprints (red box in the image).

Each group of features is analysed separately below.

![The Movincloud catalog](assets/images/extract/media/image150.png)

### Managing Movincloud catalog items

The free text search field is always available in the page, while the other filters are opened with the "Filters" button; once they are set, click on the "Search" button to filter the result list

![Filtered Movincloud catalog](assets/images/extract/media/image151.png)

!!! warning "Association between a Movincloud catalog resource/SKU and a provider catalog resource/SKU"

    To let the system calculate costs correctly, the Movincloud catalog resource or SKU must contain a reference to the actual id collected from the provider (as explained in this section), so that the cost of the resource / SKU is overridden correctly

Next to the "Search" button there is the button that clears the filters and the resource table.

Among the filters opened by the "Filters" button there is the search by tag.

Click on it and select a tag: the table then returns the resources associated with the tag selected by the user.

At the top right, the "Distribution" button shows or hides two pie charts that summarise the distribution of the resources by type and between confidential and non confidential ones.

#### Resources and relations between resources

Inside Movincloud it is possible to configure a resource of type "Relation"; this relation makes it possible to map the machines of the various providers in order to change their costs and to allow their use in the other features (for example for cost calculation)

!!! warning "Automatic relations"

    If the Movincloud catalog contains a price list resource that carries the provider UUID but has no relation, the relation is created automatically and the costs are updated accordingly.
    After a few minutes the relation is visible inside the catalog as well

To reach the relations page, in the left side menu under "Catalog" click on the entry of the Movincloud catalog resources ("SCMP Resources")

![Accessing the Movincloud catalog resources](assets/images/extract/media/image152.png)

The free text search field is always available, while the other filters are opened with the "Filters" button:

- "Select Tag": allows searching through the tags associated with the resources.
- "Select type": allows searching the resources of a single type.

##### Exporting the resources

To export the list of catalog resources contained in the list, at the top right of the page click on the "Export" button and choose the format

The operator can export the result list in .csv and/or .json format.

![Downloading the result list](assets/images/extract/media/image153.png)

##### Forced catalog update

Through the Force Sync feature it is possible to request a catalog update by clicking the "Force Sync" button at the top right of the page

![The Force Sync feature](assets/images/extract/media/image154.png)

##### Creating a catalog relation

To create a resource in the Catalog, at the top right of the page click on the "Add Catalog Resource" button.

![Option to add a resource](assets/images/extract/media/image155.png)

At this point the user is inside the page where the type of resource to create can be selected

![Selecting the type of resource to create](assets/images/extract/media/image156.png)

From the dropdown select the type of resource to create (VM, STORAGE, NETWORK, K8S or SECURITY). Then click on the "Next" button: the second step lists the taxonomies available for the chosen type, with name, description and version. Selecting one with the arrow on the right leads to the resource form; if only one taxonomy exists for the chosen type, the step is skipped automatically.

![Example of the form used to create a relation](assets/images/extract/media/image157.png)

The single parameters to enter in the "Properties" section are described in the table:

Mandatory parameters are marked with \*

| **Name** | **Type** | **Description** | **Example** |
|----|----|----|----|
| Category | string | Enter the category the resource belongs to | CAT0004BT |
| Price List Code\* | string | Enter the identifier of the price list the associations are taken from | PRC005DE |
| Confidential | boolean | When enabled, it marks the resource as confidential | false |
| Description | string | Enter a free description of the resource | Low end machine |
| Name\* | string | Enter the name of the resource | 8Core16GB- small |
| Operating System\* | string | Enter the operating system of the resource | Ubuntu 22.04 LTS |
| RAM(GiB)\* | integer | Enter here the amount of GiB used by the machines added to the relation | 16 |
| vCPUs\* | integer | Enter here the number of vCPUs used by the machines added to the relation | 8 |

The fields listed above are those of the catalog VM taxonomy: choosing another resource type, the "Properties" section offers the fields defined by the matching taxonomy.

Inside the resource creation page, fill in all the fields of the "Properties" section. After that, select one or more tags in the "Add Movincloud tag…" field and write the notes inside the "Tags & Notes" section

![Tags and notes section](assets/images/extract/media/image158.png)

Inside the "Relations" section, open the panel on the left: the "Resources that can be added" table is filtered with the "Search by name" field, with the "System Type" menu and, for VMs, with the "CPUs" and "RAM" menus

Once the resource to associate has been found, click on the "+" button on its row: the resource is moved to the left part of the page. The "-" button next to an already associated resource removes it from the relation.

Only one resource per provider type can be added: if the user tries to add another resource of the same provider, a message points it out.

!!! info "Exceptions to the one resource per provider limit"

    For VMware subsystems the limit applies to each single subsystem, so resources of several vCenters can be associated; for K8S resources the limit is not applied. The maximum number of resources that can be associated depends anyway on the taxonomy of the resource.

![Selecting the provider to associate the resources](assets/images/extract/media/image159.png)

A "single" association can be made by adding only one machine in this section; this way the system allows selecting manually, in the "Cost" section below, a custom price to associate with the resource. To do so, select the billing interval (hourly, daily, weekly, monthly) and enter on the right the cost for the selected period.

![Cost section of the relations](assets/images/extract/media/image160.png)

The "Cost" section can be filled in even when several resources are associated, but the custom price only makes sense for a single association: with more resources in relation the applied costs are defined by the percentages configured in the subsystems.

![Resources associated with the Movincloud resource](assets/images/extract/media/image161.png)

Once the resources have been added to the relation, an explanatory diagram is created automatically in the 'Relations Chart' section.

![Automatic creation of the Relation Chart](assets/images/extract/media/image162.png)

Finally, at the bottom right, click on the "Save" button to save the changes. A banner appears at the bottom informing the user that the resource has been created, and the user is redirected to the page with the resource list.

##### Using the Catalog table

###### Viewing the resource summary

To view the data of a Movincloud resource, in the "Resources" page of Catalog, in the resource list, click on the record of interest: a window appears with a few pieces of information about the resource: System, Name, Size, Update date, RAM and CPU, as shown in the following image.

![Quick detail of the catalog resources](assets/images/extract/media/image163.png)

###### Viewing the catalog relations

To view the data of a Movincloud resource, in the "Resources" page of Catalog, in the resource list, click on the kebab menu of a resource and then on "Show".

![Opening the resource in view mode](assets/images/extract/media/image164.png)

After that, the user is inside the resource page in view mode, where the data can be read but not changed.

![Full detail of the catalog resources](assets/images/extract/media/image165.png)

The detail of a resource is split into several sections:

- Details.
- Properties.
- Tags & Notes.
- Relations.
- Cost, when present
- Relations Chart.

![Properties section of the catalog items](assets/images/extract/media/image166.png)

![Tags & Notes section of the catalog items](assets/images/extract/media/image167.png)

![Relations section of the Movincloud catalog](assets/images/extract/media/image168.png)

![Relations Chart section of the resources](assets/images/extract/media/image169.png)

At the bottom right, click on the "Close" button. The user is redirected to the "Resources" page of Catalog.

###### Editing the catalog relations

To edit a Movincloud resource, in the "Resources" page of Catalog, in the resource list, click on the kebab menu of a resource and then on "Edit".

![Opening the resource in edit mode](assets/images/extract/media/image170.png)

After that, the user is inside the resource page in edit mode: unlike 'Show' mode, in 'Edit' mode the Properties, Tags & Notes, Relations and Cost sections can be changed.

At the bottom right, click on the "Save" button. A banner then appears at the bottom informing the user that the resource has been updated.

The user is also redirected to the "Resources" page of Catalog.

![Editing the relation](assets/images/extract/media/image171.png)

###### Deleting the catalog relations

To delete a Movincloud resource, in the "Resources" page of Catalog, in the resource list, click on the kebab menu of a resource and then on "Delete".

![Deleting a resource](assets/images/extract/media/image172.png)

A modal then appears, where the "Remove" button must be clicked to confirm the deletion of the resource

![Confirming the deletion of the resource](assets/images/extract/media/image173.png)

#### Resources and relations between SKUs

Inside Movincloud it is possible to configure a resource of type "Movincloud SKU"; this relation makes it possible to map the SKUs received from the providers in order to define their costs and the unit of measure shown in the system.

To reach the SKU page, in the left side menu under "Catalog" click on the entry of the Movincloud SKUs ("SCMP SKUs")

![Accessing the Movincloud SKUs](assets/images/extract/media/image174.png)

At the top there is a filter section that allows searching by:

- the search field: allows entering free text for the search.
- "Select Tag": allows searching through the tags associated with the resources.
- "Select Service Name": allows searching by service name.

##### Exporting the catalog resources

To export the list of catalog resources contained in the list, still inside the Movincloud SKU page, at the top right click on the hamburger menu and then on "Export".

The operator can export the result list in .csv and/or .json format.

![Downloading the result list](assets/images/extract/media/image153.png)

##### Creating a catalog SKU relation

To create a resource in the Catalog, still inside the Movincloud SKU page, at the top right click on the hamburger menu and then on "Add Catalog Resource".

![Option to add a "SKU" resource](assets/images/extract/media/image175.png)

At this point the user is inside the creation page of a "SKU" resource; click on the accordions in the page to see their details.

!["SKU" creation page](assets/images/extract/media/image176.png)

In the "Properties" section fill in all the fields defined in the table.

Mandatory parameters are marked with \*

|**Name**      | **Type** | **Description** | **Example** |
|----|----|----|----|
| Price list code | string |Enter the identifier of the price list the associations are taken from | PRI002FG |
| description | string  | Enter a free description of the sku | This sku is the basic vm on this provider |
| name \* |string |Enter the name of the SKU  |Simple vm sku |
| Service name  | string  | Enter the name of the service related to the SKU  | enter the name of the service |
| unit  | string  | Enter a text that will be used as the "unit of measure" shown in every feature | MB/hour |
| Unit conversion Expression \* | string  |Enter the conversion formula between the value received from the provider and the value that will be used in Movincloud (conversion between the provider unit of measure and the unit of measure set in the SKU relation). "$var" stands for the value received from the provider | $var * 24 / 100 |

![Filling in the fields, Properties section](assets/images/extract/media/image177.png)

After entering the conversion formula, the "Test expression" button must be clicked to check that it is correct.

If it has been entered correctly the button turns green and reads "Test OK"; otherwise it turns red and reads "Test failed", the formula field is marked as invalid and the relation cannot be saved.

![Confirmation of the conversion formula](assets/images/extract/media/image178.png)

Then select one or more tags in the "Add Movincloud tag…" field and write the notes inside the "Tags & Notes" section.

In the "Relation" section one or more SKUs coming from the various provider catalogs can be selected, in order to relate them to each other and unify their costs; to do so click on the "Composition" section on the left: a dark panel opens where, using drag and drop, the available SKUs can be moved to the right part.

In the right part the filters can be used to show only the relevant results. The available filters are: the source provider, the service name and a free text field (in yellow in the image).

!!! info "Note"
    The images that follow have not been updated: at the date of this revision no environment is available to take new screenshots.

![Drag and drop of the SKU relations](assets/images/extract/media/image179.png)

Once the resources have been added to the relation, an explanatory diagram is created automatically in the 'Relations Chart' section.

![Automatic creation of the Relation Chart](assets/images/extract/media/image180.png)

Finally, click the save button to confirm the creation of the SKU relation; at the end the page with the list of SKU relations opens again, where the new relation can be found inside the
list.

##### Using the Catalog table

###### Viewing the catalog resource summary

To view the data of a SKU resource, in the resource list, click on the record of interest: a window appears with a few pieces of information about the resource: System, Name, Size, Update date, name and service, as shown in the following image.

![Quick detail of the SKU resources](assets/images/extract/media/image181.png)

###### Viewing the relations in the Catalog

To view the data of a SKU resource, in the resource list, click on the kebab menu of a resource and then on "Show".

![Opening the resource in view mode](assets/images/extract/media/image182.png)

After that, the user is inside the resource page in view mode, where the data can be read but not changed.

![Full detail of the catalog resources](assets/images/extract/media/image183.png)

The detail of a resource is split into several sections:

- Details.
- Properties.
- Tags & Notes: in the "Provider Tags…" field no tag can be selected, because it is obtained automatically from the subsystem the resource belongs to; the "Add Movincloud Tag…" field allows selecting tags from a list or entering one manually; in the Notes field a text note can be entered.
- Relations: where the related provider skus are shown.
- Cost.
- Relations Chart.

![Properties section of the catalog SKU items](assets/images/extract/media/image184.png)

![Tags & Notes section of the catalog SKU items](assets/images/extract/media/image185.png)

!!! info "Note"
    The images that follow have not been updated: at the date of this revision no environment is available to take new screenshots.

![Relations section of the catalog SKUs](assets/images/extract/media/image186.png)

![Relations Chart section of the resources](assets/images/extract/media/image169.png)

At the bottom right, click on the "Close" button. The user is redirected to the page with the resource list

###### Editing the Catalog relations

To edit a SKU resource, in the Movincloud SKU page, in the resource list, click on the kebab menu of a resource and then on "Edit".

![Opening the resource in edit mode](assets/images/extract/media/image170.png)

After that, the user is inside the resource page in edit mode: unlike 'Show' mode, in 'Edit' mode the parameters of the resources can be changed

###### Deleting the catalog SKU relations

To delete a catalog SKU resource, in the resource list, click on the kebab menu of a resource and then on "Delete".

![Deleting a SKU resource](assets/images/extract/media/image172.png)

A modal then appears, where the "Remove" button must be clicked to confirm the deletion of the resource.

![Confirming the deletion of the resource](assets/images/extract/media/image173.png)


### Managing provider catalog items

Inside the Catalog module it is possible to see the list and the details of the "sizes" available on the various providers configured in Movincloud, both for the single resources (VM, STORAGE, NETWORK, K8S, SECURITY) and for the "SKU" resource groups.

#### Resources

To see the list of resources available for a provider, in the left side menu under "Catalog" open the entry that groups the provider catalogs ("Cloud Resources") and select one of the available providers; the features available in the pages of the different providers are identical.

![Resources of the provider catalog](assets/images/extract/media/image196.png)

In these pages too, at the top right, the "Distribution" button shows or hides the two charts that summarise the distribution of the resources.

##### Exporting the provider sizes

To export the list of catalog resources shown in the page, at the top right click on the "Export" button and choose the format.

The operator can export the result list in .csv and/or .json format.

![Exporting the results](assets/images/extract/media/image197.png)

##### Forced update of the catalog and of the costs

The system can be forced to update automatically, after a few minutes, all the "sizes" and their associated costs; to do so, click on the "Force Sync" button at the top right.

![The Force Sync feature](assets/images/extract/media/image198.png)

##### Resource filters

The user can filter the resource lists shown in the page: the free text search field is always available while the other filters are opened with the "Filters" button. The available filters are:

- the search field: allows searching the resources with free text.
- "Select type": allows searching the resources of one specific type only.
- "Select Tag": allows searching all the resources that carry a specific tag.

After setting one or more filters, click the "Search" button to run the search; next to it there is the button that clears the filters.

![Catalog filters](assets/images/extract/media/image199.png)

##### Viewing the resource summary

To see the preview of a resource, click on the record of interest: a modal appears with the general information about the resource, including: System, Name, Size, Update date, RAM and CPU, as shown in the following image.

![Quick detail of the catalog resources](assets/images/extract/media/image200.png)

##### Viewing the resource details

To view the data of a resource, click on the kebab menu of the resource and then on "Show".

![Opening the resource in view mode](assets/images/extract/media/image201.png)

After that, the user is inside the resource page in view mode, where the data can be read but not changed

![Resource detail from the Catalog module](assets/images/extract/media/image202.png)

At the top the resource summary is shown (system, name, size and update date); below, the detail is split into the sections:

- Properties
- Tags & Notes
- Costs
- Relations Chart, when the resource is associated with a Movincloud catalog resource

In the "Costs" section, under "Cost preview", the Region can be selected first and then the price to apply, in order to get a preview of the costs of the selected resource; if the provider exposes zones for that region, the Zone is asked as well between the two steps. When no prices are available for the chosen region, a message points it out.

![Cost section of the resource](assets/images/extract/media/image203.png)

At the bottom right, click on the "Close" button to go back to the list.

#### "On-Premise" resources

Resource catalog management in on-premise systems varies significantly and is specific to each system. In some cases the catalog feature is missing, while in others it is available but does not allow the automatic collection of the resources.

The user can define a custom "Cloud" catalog directly in Movincloud; the resources created this way can then be added to the relations of the "Movincloud catalog" resources.

To do so, the catalog resource page of an on-premise provider must be opened first; as an example "VMWare" is used here, selecting the "VMWare" entry in the group of the provider catalogs; the entries actually offered depend on the providers configured in the environment

![Accessing the On-premise catalog](assets/images/extract/media/image204.png)

Inside the page, at the top right above the filter bar, click on the "Add Catalog Resource" button: this leads to the provider specific page used to create the catalog resource.

![Creating a new resource](assets/images/extract/media/image205.png)

At this point the user is inside the page where the type of resource to create can be selected.

![Selecting the type of resource to create](assets/images/extract/media/image156.png)

From the dropdown select the type of resource to create (VM, STORAGE, NETWORK, K8S or SECURITY). Then click on the "Next" button: the second step lists the taxonomies available for the chosen type, with name, description and version. Selecting one with the arrow on the right leads to the resource form; if only one taxonomy exists for the chosen type, the step is skipped automatically.

![Example of the form used to create a resource](assets/images/extract/media/image157.png)

Inside this page, after opening the available sections, enter all the required parameters; in the "Cost" section below, a custom price can be associated with the resource. To do so, select the billing interval (hourly, daily, weekly, monthly) and enter on the right the cost for the selected period.

![Cost section of the resources](assets/images/extract/media/image160.png)

#### Provider SKUs

To see the list of skus available for a provider, in the left side menu under "Catalog" open the entry that groups the provider SKUs ("CSP SKUs" or "Cloud SKUs" depending on the environment) and select one of the available providers; the features available in the pages of the different providers are identical. Provider SKU catalogs are available for Azure, Google and Oracle.

![Resources of the provider catalog](assets/images/extract/media/image206.png)

##### Exporting the available provider sizes

To export the list of catalog resources shown in the page, at the top right click on the hamburger menu and then on "Export".

The operator can export the result list in .csv and/or .json format.

![Exporting the results](assets/images/extract/media/image197.png)

##### Filters of the resources shown

The user can filter the resource lists shown in the page: the free text search field is always available while the other filters are opened with the "Filters" button. The available filters are:

- the search field: allows searching the resources with free text.
- "Select Service Name": allows searching the resources of one single service type.
- "Select Tag": allows searching all the resources that carry a specific tag.

After setting one or more filters, click the "Search" button to run the search; next to it there is the button that clears the filters.

![Catalog filters](assets/images/extract/media/image207.png)

##### Viewing the catalog resource summary

To see the preview of a resource, click on the record of interest: a modal appears with the general information about the resource, including: System, Name, Size, Update date, service name

![Quick detail of the catalog resources](assets/images/extract/media/image208.png)

##### Viewing the resource details in the catalog

To view the data of a resource, click on the kebab menu of the resource and then on "Show". After that, the user is inside the resource page in view mode, where the data can be read but not changed

![Opening the resource in view mode](assets/images/extract/media/image201.png)

![Resource detail from the Catalog module](assets/images/extract/media/image209.png)

At the top the resource summary is shown (system, name, size and update date); below, the detail is split into the sections:

- Properties
- Tags & Notes
- Costs
- Relations Chart, when the resource is associated with a Movincloud catalog resource

In the "Costs" section, under "Cost preview", the Region can be selected first and then the price to apply, in order to get a preview of the costs of the selected resource; if the provider exposes zones for that region, the Zone is asked as well between the two steps. When no prices are available for the chosen region, a message points it out.

![Cost section of the resource](assets/images/extract/media/image203.png)

At the bottom right, click on the "Close" button to go back to the list.

### Managing "Services and Blueprints"

#### Services

To reach the "Services" feature, in the left side menu click on "Catalog" and then on the "Services" entry.

![Accessing the "Services"](assets/images/extract/media/image210.png)

The "Services" page shows a list of components called "Cards".

Each card refers to a specific service type.

![The services page](assets/images/extract/media/image211.png)

##### Filters of the "Services" page

To help the user find a specific service, a filter bar has been added above the cards; it contains three filters that can be combined:

- the "Search a service…" field: entering a text in this field updates the service list to show the services whose title or description contains the text (orange in the image).
- "Categories": the list can be filtered by one or more service categories; the category is entered manually when the service is created (green in the image).
- "Tags": one or more tags can be selected to show only the services configured with that tag (red in the image).

Using the filters together, only the services that satisfy all the given conditions are shown. In other words, the query returns only the services that match all the criteria that have been set.

![Available filters](assets/images/extract/media/image212.png)

##### Creating Services

From the "Services" page, at the top right, click on the "Add Service" button to create a new service.

![Accessing the Service creation form](assets/images/extract/media/image213.png)

Inside the creation page a service type must be selected with the "Service Type" field in order to see its mandatory parameters

![Selecting the service type](assets/images/extract/media/image214.png)

The single service types are analysed in detail in the next paragraphs.

###### "Standard" services

The first service type available in Movincloud are the "Standard" services; these services are natively integrated in the system and their behaviour cannot be changed by the user.

List of the services offered:

- CosmosDb Cassandra SQL
- CosmosDb Core SQL
- CosmosDb Mongo
- Kafka 3.2.1 on Ubuntu 20.04 LTS
- Kafka 3.2.1 on Ubuntu 22.04 LTS
- Mongo DB 5.0 on Ubuntu 20.04 LTS
- Mongo DB 6.0 on Ubuntu 20.04 LTS
- Mongo DB 6.0 on Ubuntu 22.04 LTS
- MySQL DB 8.0 on Ubuntu 20.04 LTS
- MySQL DB 8.0 on Ubuntu 22.04 LTS
- PostgreSQL 14 on Ubuntu 20.04 LTS
- PostgreSQL 14 on Ubuntu 22.04 LTS
- Redis DB 7.0 on Ubuntu 20.04 LTS
- Redis DB 7.0 on Ubuntu 22.04 LTS

!!! info "Type no longer offered on creation"

    The "Service Type" field no longer offers the "Standard Service" type: the standard services already in the catalog remain usable and editable, while new services must be created with one of the types described in the following paragraphs.

The fields of the properties section of these services are:

- "Categories": enter a free text in the field and select an already configured category from the dropdown, or add a new category by clicking the "+" button in the dropdown (orange in the page).
- "Name": the name of the service that will be shown in the matching card.
- "Description": the description of the service that will be shown in the matching card.
- "Upload File": clicking this control, an "image" file can be selected from the user's PC and will be shown in the card of the service.
- "Related Software": in this section one or more "Standard" software items can be selected, to be used later during provisioning.

![Adding a new category](assets/images/extract/media/image215.png)

Once all the data has been entered, at the bottom right "Save draft", which saves the version as a draft, and "Save and publish", which publishes it making it usable for provisioning, are available; after saving, the user is redirected to the list of the available services.

###### "IaC" services

The user can define "IaC" services by uploading a zip file containing all the files needed for the execution.

In this specific case the Movincloud system is only used to store the service and to launch its execution through the IaC Engine, so the correctness of the process cannot be checked and must be handled by the user.

Choosing the "IaC service" type, a second field is offered, "IaC tool", with the tool to use: Terraform, Ansible, Bicep, Kubernetes and Helm. The first four are described below, while Helm has a dedicated paragraph because it requires its own parameters.

**1. Ansible:**

- **Server and application orchestration:** Ansible automates the configuration and the management of servers and applications on different platforms.

- **Runs YAML playbooks:** Ansible uses YAML playbooks to define the instructions to run on the servers.

- **Requires no agent:** Ansible is agentLess, it does not require installing software on the servers to manage.

**2. Bicep:**

- **DSL language for Azure:** Bicep is an Azure specific DSL that makes it easier to define infrastructure as code.

- **Creates ARM templates:** Bicep translates the files into ARM (Azure Resource Manager) templates that Azure uses to create the resources.

- **Integrates with Azure DevOps:** Bicep integrates with Azure DevOps for lifecycle management.

**3. Kubernetes:**

- **Container orchestration:** Kubernetes is the leading platform for container orchestration at scale.

- **Automates deployment and management:** Kubernetes automates the deployment, the scaling and the management of containers in clusters.

- **Offers a tool ecosystem:** Kubernetes offers a rich ecosystem of tools and libraries for container management.

**4. Terraform:**

- **Infrastructure as Code:** Terraform is an open source tool for managing infrastructure as code.

- **Defines the infrastructure in HCL files:** Terraform uses HCL configuration files to define the desired infrastructure.

- **Supports several providers:** Terraform supports a wide range of cloud and on-premise providers.

**In short:**

- **Ansible:** ideal for automating the configuration of servers and applications.

- **Bicep:** great for defining infrastructure on Azure in a readable way.

- **Kubernetes:** powerful tool for container orchestration at scale.

- **Terraform:** flexible for managing infrastructure on several cloud providers or on-premise

Every service starts with a version number, offered in the "Version" field at the top of the page.

In the configuration of the "IaC" services a common section can be found, present in the other types as well, made of the parameters:

- "Categories": enter a free text in the field and select an already configured category from the dropdown, or add a new category by clicking the "+" button in the dropdown.
- "Name": the name of the service that will be shown in the matching card.
- "Description": the description of the service that will be shown in the matching card.
- "Tags": one or more tags the service can then be filtered by in the "Services" page.
- "Release notes": free text describing what changes in this version of the service.

![General parameters of the "IaC services"](assets/images/extract/media/image216.png)

After choosing the tool in the "IaC tool" field, the matching ".zip" file must be uploaded in the "Upload File" section; the specifications for each type are listed below:

| **Script type** | **Mandatory content of the .zip file** |
|----|----|
| Ansible              | Instance.yaml - Vars.yaml                |
| Bicep                | Main.bicep - Main.parameters.json        |
| Kubernetes           | Only .YAML files                         |
| Terraform            | Main.tf - Variable.tf - Provider.tf      |

Besides the files described in the table, a ".png / .jpg / .img" file can be added to the zip and will then be used as the image of the matching Card

![Selecting the type](assets/images/extract/media/image217.png)

Once all the data has been entered, at the bottom right "Save draft", which saves the version as a draft, and "Save and publish", which publishes it making it usable for provisioning, are available; after saving, the user is redirected to the list of the available services

###### "azure pipeline" services

The user can define "Azure Pipeline" services. This service type allows Movincloud to invoke the execution of a remote DEVOPS pipeline, usable through the provisioning feature

In the configuration of the "Azure Pipeline" services a general section can be found, made of the parameters:

- "Categories": enter a free text in the field and select an already configured category from the dropdown, or add a new category by clicking the "+" button in the dropdown.
- "Name": the name of the service that will be shown in the matching card.
- "Description": the description of the service that will be shown in the matching card.

![General parameters of the "Azure pipeline service"](assets/images/extract/media/image218.png)

For this service too, through the "upload File" field, a ".zip" file can be uploaded containing a ".png / .jpg / .img" file that will then be used as the image of the matching Card.

Then the specific parameters of the service must be filled in; in particular:

- "Organization": the name of the DevOps organization where the pipeline is.
- "Project": the name of the DevOps project where the pipeline is.
- "PAT": the private personal access token generated from the "Azure DevOps" portal.

Once these fields have been filled in, the "Test" button can be clicked to check the entered parameters.

If the entered data is not valid, several error messages are shown pointing out which parameter is wrong (for example: "Specified Organization is not valid.") and the button turns red and reads "FAIL"; when all the parameters are correct the button turns green and reads "OK".

![Specific parameters of the Pipelines](assets/images/extract/media/image219.png)

Once the test has been passed, the pipeline to run can be selected with the "Select Pipeline" field, clicking on one of the available options.

!!! info "Note"
    The images that follow have not been updated: at the date of this revision no environment is available to take new screenshots.

![Selecting the pipeline](assets/images/extract/media/image220.png)

Once all the data has been entered, at the bottom right "Save draft", which saves the version as a draft, and "Save and publish", which publishes it making it usable for provisioning, are available; after saving, the user is redirected to the list of the available services

###### "HELM" services

"HELM" services can be configured in Movincloud as well, by selecting the "IaC service" type and, in the "IaC tool" field, the "Helm" tool. With the "Chart source" field the origin of the chart is chosen: "Helm repository or OCI reference", giving its repository in the fields that follow, or "Uploaded file (.tgz or .zip)", uploading the chart together with the service; in this second case the file must contain Chart.yaml, at the top level or inside a single folder, and must not exceed 10 MB.

To configure these services the following parameters must be entered:

- "Categories": enter a free text in the field and select an already configured category from the dropdown, or add a new category by clicking the "+" button in the dropdown.
- "Chart name": the actual name of the HELM CHART that will be used.
- "Chart repository": the URL of the repository that contains the HELM CHART to use.
- "Repository username": if the repository above is private, a username must be given to access the repository.
- "Repository password": if the repository above is private, the password of the user given above must be entered.
- "Chart version": states which version of the chart to use.
- "Cluster": states the cluster where the application is to be installed.
- "Description": the description of the service that will be shown in the matching card.
- "Image": in this section a .png file can be uploaded and will be used as the image of the service in the interface.
- "Immutable": selecting this flag, the settings of the service cannot be changed during provisioning.
- "Namespace": enter the name of the namespace to deploy into
- "Name": the name of the service that will be shown in the matching card.
- "Configuration (values.yaml)": in this section the values.yaml file to be used for provisioning can be uploaded.
- "Values schema": optional, it is the JSON schema of the values; when it is given, the service parameters are offered as a guided form instead of a text editor when the service is ordered

![General parameters of the "HELM Services"](assets/images/extract/media/image221.png)

For these services it is also possible to prevent any change to the service, by selecting the "immutable" entry and entering a namespace and a cluster where the applications are to be deployed

!["immutable" parameter](assets/images/extract/media/20250605003.png)

Once all the data has been entered, at the bottom right "Save draft", which saves the version as a draft, and "Save and publish", which publishes it making it usable for provisioning, are available; after saving, the user is redirected to the list of the available services

###### "GitOps (Argo CD)" services

With the "GitOps (Argo CD)" type the service is not uploaded to the catalog as a package, but described by stating where the manifests to apply are: Argo CD then keeps the cluster aligned with the content of the repository.

The parameters to enter are:

- "Nome servizio" (service name) and "Descrizione" (description): the name and the description that will be shown in the card of the service.
- "Repository Git": the address of the repository that contains the definition to apply.
- "Percorso nel repository" (path in the repository): the folder, inside the repository, the manifests are read from.
- "Branch, tag o commit": the reference to follow, "main" by default.
- "Formato" (format): states how the definition is written, choosing between HELM, KUSTOMIZE and DIRECTORY.
- "Parametri Helm predefiniti (JSON)" (default Helm parameters): optional, allows stating the values to pass to the chart.

![Parameters of the GitOps (Argo CD) service](assets/images/extract/media/CA01.png)

In the "Accesso al repository Git" (Git repository access) section the credentials used to read the repository are chosen: either "Repository pubblico senza credenziali" (public repository without credentials) or a connection already configured for the tenant. With the "Nuova connessione o rinnovo token" (new connection or token renewal) button the connection name, the Git username and the PAT are entered, while "Verifica accesso Git" (check Git access) checks that the credentials work.

![Git repository access](assets/images/extract/media/CA02.png)

!!! info "Where the token is stored"

    The token is not stored among the parameters of the service but in Argo, and each service can use a different connection. Connections are managed per single tenant: if more than one tenant is selected in the portal, only one must be selected before creating or renewing them.

###### "Managed Service"

"Managed Services" are the services managed by the platform: they are not described with a parameter form but with a single YAML definition file, written in the editor available in the page.

![Editor of a Managed Service definition](assets/images/extract/media/CA03.png)

In the "Standard environment" section the allowed provider types and the preferred subsystem are stated: by giving it, whoever orders the service finds it already selected and skips the environment choice step.

To avoid starting from an empty page, the "Use an example" button, which loads an example definition in the editor, and the "Load a published version" field, which loads one of the already published definitions again, can be used.

The flow is the following:

- Enter the YAML content of the definition in the editor and click "Validate and preview": until the definition passes the checks the service cannot be saved.
- When the check succeeds, name, description, categories and card image are taken from the definition itself, and so is the version of the service.
- With "Save and publish" the definition is installed in the cluster. During the publication the draft stays locked; if the publication does not complete, a button to retry it is available.

![Publishing a Managed Service](assets/images/extract/media/CA04.png)

##### Service versions

Catalog services are versioned: every card shows the version number and the state of that version, which can be "Draft" (a draft that is not available yet), "Published" (published and usable for provisioning) or "Deprecated" (no longer offered for new deployments).

![Version and state in the card of a service](assets/images/extract/media/CA05.png)

In the service page the available buttons depend on the state of the open version.

- "Save draft": saves the changes without making the version available.
- "Save and publish": publishes the version, making it usable for provisioning.
- "Create draft from this version": creates a new draft starting from the current version.
- "Deprecate version": makes the version no longer available for new deployments, while the instances already created keep their own version.

![Managing the versions of a service](assets/images/extract/media/CA06.png)

!!! info "Published versions cannot be changed"

    A published version is immutable: to change the configuration of a service a new version must be created starting from the existing one.

##### Editing and Deleting Services

Besides creating a Service, it can be edited and deleted with the two buttons at the bottom right of every card

![Operations available for the Services](assets/images/extract/media/image222.png)

- To edit the information of a "Service", click on the pencil shaped button inside the card. Then, inside the form, the user can change the data needed and save with the buttons at the bottom right. After that, the user is inside the "Service" page.

![Edit page of a service](assets/images/extract/media/image223.png)

- To delete a "Service", click on the bin shaped button inside the card. A modal then appears asking whether to delete only the selected version ("Delete this version") or the whole service with all its versions ("Delete the whole service").

![Deleting a service](assets/images/extract/media/image224.png)

#### Managing Blueprints

To reach the "Blueprint" feature, in the left side menu click on "Catalog" and then on the "Blueprints" entry.

![Accessing the "Blueprints"](assets/images/extract/media/CA07.png)

The blueprint page shows the list of the blueprints configured in the system.

![The Blueprint page](assets/images/extract/media/image225.png)

##### Adding a new blueprint

From the "Blueprint" page the user can create a new blueprint, reaching the dedicated section as shown in the figure, clicking the "hamburger menu" at the top right and selecting the "Add Blueprint" option.

![Adding a new Blueprint](assets/images/extract/media/image226.png)

The user is redirected to step 1 of the creation of a "Blueprint", where all the general information about the blueprint can be entered. After entering the data, click the "Save blueprint" button to save the draft of the blueprint; for the details about the status see the next paragraph.

This step also contains the parameters that define on which systems the blueprint can be used:

- "Supported provider types": the allowed provider types; leaving the field empty the blueprint can be used on any type.
- "Subsystem": the subsystem to use, which is selected automatically during provisioning when it is still available.

![Blueprint step 1](assets/images/extract/media/image227.png)

A confirmation modal opens; once "yes" has been clicked to continue, the user sees step 2 of the creation of a blueprint.

Clicking "No" cancels the creation of the draft.

![Blueprint draft confirmation](assets/images/extract/media/image228.png)

In step 2 of the creation of a Blueprint, click inside the "Upload File" field and, using the windows upload dialog, select the ".CSAR" file that contains the Blueprint.

After selecting a file, click on the "Upload" button at the bottom right to start the validation process of the file, following the list of states described in the paragraph

![Uploading the file](assets/images/extract/media/image229.png)

##### Blueprint status

Since "Blueprints" are complex objects that must be configured properly, a validation system for the uploaded files has been added, so that only the correctly configured "Blueprint" services can be used.

There are 4 possible "STATUS" values, shown as coloured labels in the card of every blueprint:

1. Ready to use (green): states that the blueprint is configured correctly and can be used during "Provisioning".
2. Validating (yellow): states that Movincloud is validating the content of the Blueprint; while the validation is running the list refreshes automatically every 30 seconds.
3. Has error (red): states that the uploaded file is not valid and must be uploaded again by the user after correcting it.
4. Draft (grey): states that the "blueprint" has been created as a draft but does not contain the required CSAR file; once the file has been uploaded the blueprint moves to the Validating status.

![Blueprint status](assets/images/extract/media/image230.png)

##### Viewing, Editing and Deleting the Blueprints

Every card contains the button of the main feature and, in the arrow next to it, a menu with the other available features:

the "Show" feature: allows viewing the details of the blueprint; once clicked, the user is redirected to the blueprint view page.

- Properties: in this section the basic information about the blueprint can be read.
- Provisioning plan: this section contains the bpmn chart that gives a graphical representation of the "steps" defined by the "Blueprint".
- Topology: the topology of a blueprint is the arrangement of the components in a Kubernetes cluster. In this section the structure of the system among the different pods, services and components can be seen graphically.

!!! info "Draft blueprints"

    For blueprints in "Draft" state the main feature is "Finish configuration", which leads back to the CSAR file upload step, and the "Edit" entry is not offered.

![Sections of the Blueprint "view" page](assets/images/extract/media/image231.png)

The "Edit" feature allows viewing and changing all the parameters of the blueprint, including its CSAR file; it contains the following sections:

- Properties: in this section the basic information about the blueprint can be changed
- Provisioning plan: this section contains the bpmn chart that gives a graphical representation of the "steps" defined by the "Blueprint". This section contains three buttons to change the plan: the first one, shaped like a folder, uploads a new BPMN file in the edit page; the second one, "download", downloads the bpmn file currently shown; the third one on the right, "Upload", overwrites the bpmn file currently available for the blueprint.
- Topology: the topology of a blueprint is the arrangement of the components in a Kubernetes cluster. In this section the structure of the system among the different pods, services and components can be seen graphically.
- Update Model: in this section, available in edit mode only, the CSAR file can be uploaded; making this change the Blueprint goes back to the "Validating" state so that its content can be validated.

![Sections of the Blueprint "edit" page](assets/images/extract/media/image232.png)

![Plan section of a Blueprint](assets/images/extract/media/image233.png)

![Topology section of a Blueprint](assets/images/extract/media/image234.png)

![Model section of a Blueprint](assets/images/extract/media/image235.png)

The "Delete" feature: allows deleting the blueprint from the system permanently. To do so, just confirm the deletion by clicking the "Yes" button shown in the deletion confirmation modal.

![Deleting a Blueprint](assets/images/extract/media/image236.png)

### Reporting tools

The reporting feature, specific to each feature, allows generating global reports of the information available for the various
providers; inside the pages it is also possible to create files to make sharing the information easier.

To reach the feature, in the left side menu under "Catalog", click on the "Reports" entry

![Accessing the Catalog report](assets/images/extract/media/image141.png)

#### Available report types

**Missing SKU** – List of the provider SKUs that are not present in the Movincloud catalog price list, when there is one. As a consequence, the customer price for the missing SKUs is given by the discount/markup percentage configured in the Administration section

#### Creating a report

At the top right of the page the "New Report" button can be clicked to start the creation of a report; a modal is shown containing the list of the available report types.

![Creating a new report](assets/images/extract/media/image142.png)

Once the report type has been selected, click on the "Configure" button to select the providers to include in the report. In the window that opens there is the "Date Range" field with the date range of the data to include, the "Provider" field that allows selecting one or more providers already present in the system, and then one or more subsystems to include in the report can be selected; if no providers are selected, no subsystem can be selected. Finally there is a "tag" section to include only the resources that carry the given tag

![Report configuration](assets/images/extract/media/image143.png)

At this point the user can choose between two different actions:

- Creating a static report that will be stored in the system.
- Scheduling a report to be generated periodically.

To confirm the creation of a static report, check that "One-Shot" has been selected for the "Report type" field and click the "Submit" button below.

After a loading time the newly generated report can be seen in the list.

![List of the reports that have been run](assets/images/extract/media/image144.png)

##### Scheduling the report

If instead the automatic execution of the reports is to be scheduled, "Recurring" must be selected for the "Report Type" field; in this case the window is updated to show the additional parameters for the configuration of the periodic report.

The parameters to enter, grouped in the "Delivery Options" and "Scheduling Options" sections, are:

- "Schedule Dates Mode": states how the data range of each execution is calculated, choosing between "Time Period" (a predefined period), "Last N days" (the last N days) and "Fixed Dates" (fixed dates).
- "Data Period": the period of the data to include in the report, consistent with the chosen mode.
- Period: allows composing the frequency at which the report is sent (hourly, daily, weekly, ...) with the dedicated editor; the times given are in UTC and the matching cron expression is shown below the editor.
- "First schedule now": when selected, the first execution is run immediately.
- "First Schedule Date" and "First Schedule Time": date and time of the first planned execution.
- "Do not set end schedule date": when selected the schedule has no expiry; otherwise the end date and time must be given.
- "Receive only if not empty": when selected the file is not sent if it contains no information.
- "Report's language": allows selecting the language used in the report.
- File format: allows selecting one or more file types to include in the mail.
- User E-mails: allows entering a mail address the reports are sent to; after entering a mail it must be confirmed by pressing "Enter" on the keyboard; once pressed, the mail just entered moves to the box below and the field is cleared, so that another mail can be entered if needed.

![Parameters of the scheduled reports](assets/images/extract/media/image145.png)

Once all the parameters have been configured, the "Submit" button becomes clickable; click it to confirm the creation and, after a loading time, the newly generated report can be seen in the list.

![List of the reports that have been run](assets/images/extract/media/image144.png)

##### List of the scheduled reports

To see the list of the scheduled reports, select the "Scheduled" tab at the top left of the reports page
.

![List of the scheduled reports](assets/images/extract/media/image146.png)

This page contains the list and the related information of the scheduled reports present in the system; for each result, clicking the "Three dots" button on the right, four operations are possible:

- Viewing the last generated report.
- Editing the settings of the schedule; the selected providers or subsystems cannot be changed.
- Deleting the schedule to stop the e-mails from being sent.
- Suspending or resuming the schedule ("Disable schedule" / "Enable schedule") without deleting it.

![Editing a schedule](assets/images/extract/media/image147.png)

##### Using the reports

Clicking on the row of a static report, or using the "Show report" button available for the scheduled ones, the detail page of the selected report can be seen.

Below the title of the report the filters used to generate it and the date range of the data are shown.

Further below there is the summary table of the results; if the report contains data, the "PRINT" and "EXPORT" buttons appear on the right.

Clicking on the "PRINT" button, a print preview modal appears. To print the report, click on the button at the bottom right, "Print": the printing then starts.

Clicking on the "EXPORT" button, the report can be exported in ".csv", ".json" or ".pdf" format.

To go back to the report list, at the bottom right click on the "CLOSE" button, or at the top left click on the arrow pointing left, next to the title of the report.

![Report details](assets/images/extract/media/image148.png)
