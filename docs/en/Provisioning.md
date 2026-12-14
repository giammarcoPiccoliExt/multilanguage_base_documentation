# Provisioning

Provisioning is one of the most important Movincloud features: through its modules, runtime resources can be allocated inside the providers managed by the platform.

For a resource to be provisionable, the Movincloud catalogue must hold a relation between the resource and the matching catalogue resource of the provider.

To reach the feature, click the menu icon at the top left and select the “Provisioning” entry. As shown in the figure:

![Opening Provisioning](assets/images/extract/media/image6.png)

The menu of the feature covers the “Dashboard”, the resource provisioning pages (“Virtual Machines”, “Data Stores”, “Kubernetes” and the entries grouped under “Networking” and “Security”), the “Edge” images, the “Services” and the “Blueprints”.

### Dashboard

On entering the feature, the “Dashboard” opens, summarising the provisioning carried out in the system. The “Refresh” button at the top right reloads the charts and the table.

Four cards sit at the top: the first reports the total of the subscribed provisioning, the other three the totals of “Resources”, “Services” and “Blueprints”. Clicking one of these three cards switches the table at the bottom of the page to the matching category.

The charts follow: a bar chart with the total of the provisioning broken down by type and three doughnut charts with the state of the provisioning of each category.

![Charts of the Provisioning page](assets/images/extract/media/image282.png)

At the bottom of the page, the “Subscribed provisioning” section shows the results in a table. The tabs above the filter bar choose the category to display: “Resources”, “Services”, “Workflows” and “Blueprints”.

The two buttons at the right of the filter bar run the search and clear the filters, and the active filters are listed below the bar. The available filters depend on the selected tab:

- on “Resources” the results are filtered by resource type and, for the types that provide them, with the subtype selection buttons;
- on “Services” the “Hide blueprint-related records” checkbox is available, useful to leave out of the list the provisioning generated as subprocesses of a blueprint;
- on “Workflows” the flow is chosen from the “Flow” dropdown.

![Filters and tabs of the dashboard](assets/images/extract/media/image283.png)

### Details of the Provisioning table

#### “Resources” and “Services”

The table reports the general information of every provisioning carried out and its state, which can be “Started”, “Running”, “Completed”, “Failed”, “Canceled” or “Uninstalled”.

![Provisioning table](assets/images/extract/media/image284.png)

From the table it is possible to:

- click the row of a failed provisioning to edit it and run it again;
- click “Output Message” to read the response received from the Terraform module;
- click “State” to display the graph and the list of the provisioned resources;
- click “Output Files” to download the files returned by the processing;
- delete the provisioning from the list, confirming the operation in the window that is offered.

“Output Message” and “State” open their content in a panel below the row.

![Log returned by Terraform](assets/images/extract/media/image285.png)

![Graph of the provisioned resources](assets/images/extract/media/image286.png)

#### Uninstalling HELM services

On the “Services” tab, the services installed with Helm and completed successfully offer the “Uninstall (only Helm scripts)” button, with the “Stop” icon.

![Uninstall a HELM service](assets/images/extract/media/20250605001.png)

Clicking the button asks for a confirmation: on confirming, Movincloud removes all the Helm resources deployed in the given namespace and the provisioning moves to the “Uninstalled” state.

![Uninstall confirmation](assets/images/extract/media/20250605002.png)

#### “Blueprints”

!!! info "Note"
    The figures in this section have not been updated: as of this revision there is no environment from which to take new screenshots.

On the “Blueprints” tab the results are split into two tabs: “To be completed” and “Completed/Failed”.

![Table of the blueprint provisioning](assets/images/extract/media/image287.png)

Clicking a row opens the detail of the blueprint provisioning.

If the blueprint is still to be completed, the management page described in the *Blueprint management page* paragraph opens, where the operations needed to complete it are carried out.

![Blueprint to be completed](assets/images/extract/media/image288.png)

If the blueprint is completed, the same page opens, but the “Tasks” panel has nothing left to work on.

![Completed blueprint](assets/images/extract/media/image289.png)

#### “Workflows”

On the “Workflows” tab the results are split into the “Workflows to be completed” and “Completed/Failed Workflows” tabs, and for every workflow the table reports the flow and the phase reached. The “Continue” button resumes a workflow ready for the next step; the “Launched Provisioning” column opens the list of the provisioning already run by the workflow, from which the Terraform log, the Terraform state and the output files are reached.

### Creating a provisioning

#### Provisioning resources

The “Virtual Machines”, “Data Stores”, “Kubernetes” entries and those grouped under “Networking” and “Security” show the list of the provisionable resources of that type, as they are defined in the Movincloud catalogue. If the list is empty, the catalogue does not hold a relation with a resource of the provider yet.

The operations are identical for all these entries: only the parameters to enter during the creation change.

![List of the provisionable resources](assets/images/extract/media/image290.png)

To start the provisioning, click the row of the required resource: the wizard opens in three steps, “Subsystem”, “Config” and “Plan”. The headers of the three steps can be clicked and allow going back to a step already filled in.

In the “Subsystem” step, select the target subsystem, where the resources will be provisioned, from the dropdown. Once selected, a card with the characteristics of the resource that will be provisioned appears at the right; if the subsystem is not supported or has problems, this is reported with a message and it is not possible to carry on. Click “Next” to move to the second step.

![Subsystem selection](assets/images/extract/media/image291.png)

In the “Config” step, fill in the form with the parameters of the resource. The “Reset” button clears all the fields, “Submit” validates the data and leads to the third step.

When the form is split over several pages, the configuration steps appear at the top with the indication of the current page, and the “Back” and “Next” buttons allow moving between the pages: “Submit” appears on the last one.

![Filling in the provisioning form](assets/images/extract/media/image293.png)

The “Plan” step shows the provisioning plan returned by Terraform, with all the parameters of the resources that will be configured, and the cost forecast below it.

!!! info "Note"
    The figures that follow have not been updated: as of this revision there is no environment from which to take new screenshots.

![Provisioning plan and cost forecast](assets/images/extract/media/image294.png)

Three buttons sit at the bottom right: “Back” returns to the “Config” step to change the parameters, “Reset” goes back to the beginning of the wizard and “Apply” sends the provisioning request.

After the “Apply” the user is taken back to the dashboard, where the progress of the provisioning just requested is followed. Once the operation is complete, the resource appears in the inventory after a few minutes.

![Dashboard with the new provisioning](assets/images/extract/media/image295.png)

#### Provisioning services

The “Services” entry shows the services available in the catalogue as a list of cards. Every card reports the name, the categories, the description and the script type of the service, and the “Service version to deploy” dropdown allows choosing which published version to subscribe to. The filters at the top search by text, by category and by tag.

The “Service instances” button, at the top right, opens the read-only list of all the services already ordered, with their state.

![List of the available services](assets/images/extract/media/image296.png)

Click “Subscribe” on the card of the required service: the order page opens. At the top are the name of the service, the delivery type — “Terraform”, “Ansible”, “Bicep”, “Kubernetes manifests”, “Helm”, “GitOps”, “Azure Pipeline” or “Managed Service” — the engine that runs it and the expected steps.

The parameters to fill in and the presence of the preview depend on the type of the service: the paragraphs that follow describe one type at a time.

![Subscribing to a service](assets/images/extract/media/image297.png)

##### “Terraform” services

In the “Configuration” step, select the subsystem on which to carry out the operation and fill in the form with the parameters of the service; if the service has no parameters, a note stating that no configuration is needed takes the place of the form.

Click “Preview” to move to the next step, where the plan returned by the provisioning module is summarised together with the service, the target and the configuration entered. Click “Apply” and confirm the start, or “Back” to correct the configuration.

The user is then taken back to the dashboard, where the new service appears in the “Running” state and then moves to “Completed” or “Failed” depending on the outcome.

![Dashboard with the subscribed services](assets/images/extract/media/image300.png)

##### “Ansible” services

The path is the one of the Terraform services, preview included. In the “Configuration” step, instead of the subsystem, the machines on which to run the playbook must be given, each one with host name, user and password.

##### “Bicep” services

The path is the one of the Terraform services, preview included. In the “Configuration” step, besides the subsystem, the resource group and the location in which to deploy are mandatory.

##### “Kubernetes manifests” services

In the “Configuration” step, instead of the form, the editor of the manifests held in the package is offered, from which the single files can be added, edited, uploaded and downloaded. These services have no preview: the button at the bottom of the page is “Start” and the order begins as soon as it is submitted.

##### “GitOps” services

In the “Configuration” step the target cluster and namespace must be given, besides the parameters of the service. These services have no preview either: they are started with “Start”.

##### “Azure Pipeline” services

Click the “Subscribe” button matching an “Azure Pipeline” service. In the “Configuration” step the branch of the pipeline to run must be selected; the parameters form is built on those required by the pipeline itself.

Once the parameters are filled in, click “Start”: the pipeline starts straight away, with no preview, and the progress is followed from the dashboard.

##### “Helm” services

The Helm services have an order page of their own. In the first step, select the target cluster and fill in “Release name” and “Namespace”, both mandatory.

![Cluster selection](assets/images/extract/media/image305.png)

On the same page are the editor of the “Values” and the “Guided parameters” form, when the catalogue defines one.

![Configuring a Helm service](assets/images/extract/media/image306.png)

Click “Next” to open the “Preview”, which summarises the release, the namespace and the parameters and reports whether the values have been changed compared with those of the catalogue. Click “Start” and confirm to begin the installation; “Back” goes back to the configuration.

![Dashboard with the subscribed services](assets/images/extract/media/image300.png)

##### “Helm” services with immediate installation

When a Helm service is immutable, already has the cluster given in the catalogue and provides no parameters, nothing is left to choose: clicking “Subscribe” opens a window that starts the installation without opening the order page.
Once “subscribe” is selected, the system starts the provisioning automatically and takes the user back to the dashboard page to monitor the results.

##### “Managed Service”

The Managed Services have a wizard of their own, with the “Plan”, “Instance name”, “Environment” and “Review” steps. In the first one the plan is chosen among those published; when the service has only one, a note states that the configuration is managed by the platform. The “Instance name” step collects the name to assign to the instance and the parameters expected by the plan, while the “Environment” step asks where to run the service and does not appear when the service already has a valid default environment.

From the “Review”, on confirming the order, the service is created straight away and its progress is followed in the inventory.

![Order summary](assets/images/extract/media/image304.png)

#### Provisioning “Edge” images

The “Edge” entry shows the images that can be applied to the edge devices.

![Opening the Edge page](assets/images/extract/media/image307.png)

The page is empty when it opens: selecting an edge subsystem from the “Subsystem” filter brings up all the images available inside it.

![Images available in the subsystem](assets/images/extract/media/image308.png)

Selecting an image opens, at the right, a section that allows selecting a compatible inventoried machine from the list.

Once a machine is selected, click “Apply” and confirm the operation: the user is taken back to the dashboard, where the outcome can be checked.

!!! info "Note"
    The figures that follow have not been updated: as of this revision there is no environment from which to take new screenshots.

![Edge deploy confirmation](assets/images/extract/media/image309.png)

#### Provisioning “Blueprints”

The “Blueprints” entry shows the available blueprints as a list of cards, with name, description and state. The “Subscribe” button is available only on the blueprints in the “Ready to be deployed” state: on those in draft, under validation or failed, provisioning is not allowed.

![List of the blueprints](assets/images/extract/media/image296.png)

##### Requesting the execution of a blueprint

Clicking “Subscribe” opens the wizard with the “Select a subsystem”, “Fill out your parameters” and “Start provisioning” steps. If the blueprint already has a valid default subsystem, this is applied automatically and the first step does not appear.

![Subsystem selection](assets/images/extract/media/image310.png)

In the “Fill out your parameters” step, the parameters of the blueprint are split between mandatory and optional; the fields marked with the asterisk must be filled in to carry on.

![Entering the parameters](assets/images/extract/media/image311.png)

In the “Start provisioning” step the outcome of the start is shown and, after a few seconds, the user is redirected to the dashboard filtered on the blueprint provisioning to be completed.

![Request sent successfully](assets/images/extract/media/image312.png)

##### Blueprint management page

To work on a blueprint, select it among the “To be completed” of the dashboard: the management page opens, split into the panels

- “Process Diagram”, which represents the steps of the blueprint graphically and marks the one being run;
- “Variables”, with the parameters entered manually or computed during the execution;
- “Tasks”, from which the steps that require a manual action are handled;
- “Subprocesses”, with the state of the automatic operations already run.

The “Abort execution” button stops the blueprint, after a confirmation, and can be used only when no subprocess is still running.

![Blueprint management page](assets/images/extract/media/image313.png)

###### Automatic steps

Of the automatic steps the system handles the creation and configuration of the resources and the deploy of the applications. Their state and their outcome are visible in the “Subprocesses” panel, where the buttons at the right of every row allow consulting the output message and downloading its content.

![Subprocesses panel](assets/images/extract/media/image314.png)

###### Manual steps

!!! info "Note"
    The figures in this section have not been updated: as of this revision there is no environment from which to take new screenshots.

The steps that require an action appear in the “Tasks” panel. To work on them they must first be taken over with “Claim”.

![Claiming a task](assets/images/extract/media/image315.png)

The “Confirm claim” window opens: clicking “Yes” assigns the task to the user and it can no longer be worked on by others.

![Claim confirmation](assets/images/extract/media/image316.png)

Once claimed, the assignee is shown below the name of the task and two buttons are available: “Unclaim”, which puts the task back among the available ones, and “Complete”, which opens the form of the manual action.

![Task management buttons](assets/images/extract/media/image317.png)

Clicking “Unclaim” asks for a confirmation in the “Confirm unclaim” window: on confirming with “Yes”, the task becomes available again and another user can claim it.

![Releasing the task](assets/images/extract/media/image318.png)

The form opens with the “Manual intervention required” message and holds one or more fields defined in the blueprint: numeric, text, boolean or date fields. Once the fields are filled in, click “Complete” to confirm.

![Numeric fields in the form of a task](assets/images/extract/media/image319.png)

![Text fields in the form of a task](assets/images/extract/media/image320.png)

In the date fields the day and the time are chosen from the calendar.

![Date field in a task](assets/images/extract/media/image322.png)

Once the task is complete, the process diagram is updated and the next step of the blueprint becomes active.

![Next step active](assets/images/extract/media/image321.png)

The procedure is the same for all the manual tasks: whatever the type of data to enter, the task must always be claimed first.

Among the fields of the manual tasks there may be a multiple-choice field, which determines the path of the flow.

![Multi-choice field](assets/images/extract/media/image323.png)

It is a selection-only field: a free value cannot be entered, a choice is made among the available options. Which ones they are, and which path they trigger, is set by the blueprint; in the one in the figure, for example, there are three: “Repeat” runs the previous steps again, “Insert date” moves to the next step and “End” closes the execution with no further operation.

![Values of the Multi-choice field](assets/images/extract/media/image324.png)

![Paths of the flow depending on the choice](assets/images/extract/media/image325.png)

Once all the steps are complete, the process diagram shows the finished flow and in the “Tasks” panel it is no longer possible to claim operations; in the “Subprocesses” panel the outcome of all the automatic steps remains available.

![Completed blueprint](assets/images/extract/media/image326.png)

### Editing a provisioning carried out

A provisioning that has been carried out and turns out failed can be corrected and run again. Editing is available only for the provisioning of the “Resources” type.

To start it, click the row of the failed provisioning in the table of the dashboard.

![Starting the edit of a provisioning](assets/images/extract/media/image327.png)

The “Configuration” step of the wizard opens, with the parameters entered previously already filled in; the “Subsystem” step cannot be changed.

![Configuration parameters](assets/images/extract/media/image328.png)

Once the parameters are corrected, click “Submit” to move to the “Plan” step and then “Apply” to send the new request: the user is taken back to the dashboard, where the outcome of the new execution is checked.

![Provisioning summary and cost table](assets/images/extract/media/image330.png)
