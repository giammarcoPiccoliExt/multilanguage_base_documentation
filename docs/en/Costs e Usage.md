# Cost and Usages

Through the APIs made available by the providers, Movincloud collects the cost details of the inventory assets.

Should a provider not expose any cost data, costs can be entered editorially in the catalog, so that they can then be counted within this feature.

Costs are collected broken down by daily cost and by resource. They are then normalised and aggregated, as happens for the metrics, to allow a uniform view on the dashboard.

!!! danger "Warning"
    As also stated on the cost dashboards, the data of the last 48 hours has not yet been confirmed by the relevant providers. The table below can be used as a reference, but for the details it is necessary to check the documentation of the specific provider.

For example:

| **Cloud Provider** | **Tool/Method** | **Update times** | **Notes** |
|----|----|----|----|
| Azure | Cost using export file | 6/7 days | in the first 6 days of the following month the costs of the previous month are consolidated |
| Azure | Cost Management | 8-24 hours | Consolidated data updated within 24/48 hours; longer delay than others. |
| Google Cloud | Billing Dashboard | A few hours, 24 hours at most | Almost real-time updates; consolidation up to 24 hours. |
| Google Cloud | BigQuery Export | Every hour | Minimal delay for advanced analysis through BigQuery. |
| Oracle Cloud | Cost Analysis | 4-6 hours, 24 hours at most | some services may have longer delays. |
| AWS | Cost Explorer | 8-24 hours | Aggregated data updated within 12-24 hours. |
| AWS | Cost and Usage Reports (CUR) | 8-24 hours | Detailed reports with a similar delay. |
| AWS | CloudWatch Metrics (Billing) | Every 6 hours | almost real-time monitoring. |
| AWS | Budget Alerts | 3-5 hours | Fast notifications when the budget thresholds are exceeded. |

The Costs section is opened from the side menu, as shown in the figure, and is organised into the following entries:

- **Dashboard** – the general cost dashboard.
- **Dashboard Customer** – the dashboard with the recalculated Movincloud costs only.
- The dashboards per resource type: **Virtual Machines**, **Data Stores**, **Clusters**, the **Networking** group and the **Security** group.
- **Usages** – the consumption dashboard.
- **Cost Management** – cost centers and budgets.
- **Reports** – the cost reporting.

![Opening Costs](assets/images/extract/media/image238.png)

### Cost dashboard

The general dashboard shows the spending trend over the selected period: the total costs, the markup applied and the breakdown per provider, with, further down, the resource aggregation charts, for example per region or per service type. As shown in the figure:

![Cost dashboard](assets/images/extract/media/image239.png)

The cost and usage dashboards are Grafana dashboards integrated into the platform: the charts, their titles and their order are the ones configured on the dashboard and can be customised, as described in “Customising the cost and Usage dashboards”.

To analyse a single resource type the dedicated menu entries are used (Virtual Machines, Data Stores, Clusters, Networking, Security), which open the same dashboard filtered on that type. As shown in the figure:

![Filtering per resource type](assets/images/extract/media/image240.png)

#### Filters of the Costs section

Within the page a set of filters is available, which can also be selected at the same time to filter the results of the dashboard.

The main filter is the display period, which is at the top right. Clicking on it opens a selection window where it is possible either to enter a custom time range, using the “From” and “To” fields on the left, or to select a predefined time range from the list.

![Cost time filter](assets/images/extract/media/image241.png)

At the top left of the page the retrieved resources can be filtered by:

- **Tags**
- **Provider**
- **CMP Account**

Every filter allows multiple values to be selected and the filters can be combined with each other to reach the desired granularity. As shown in the figure:

![Filters of the costs feature](assets/images/extract/media/image242.png)

#### Overview of the data shown

The charts of the dashboard are grouped into the sections described below.

##### “General” section

This section shows summary charts representing the provider and Movincloud costs, based on the filters applied.

In detail:

- **Provider Total Cost:** chart containing the total sum of the original provider costs.  

- **Customer Cost Difference:** chart containing the cost difference between the sum of the Movincloud costs charged to the customer and the sum of the original provider costs.  
  *It is used to monitor the profit margins and the competitiveness of the prices offered to the customer.*

- **Customer Cost Trend:** chart containing the total of the Movincloud costs charged to the customer, with the related profit/loss percentage.  
  *It allows the economic trend over time to be observed and peaks or anomalies in the costs to be detected.*

- **Provider Spend:** chart containing the sum of the original costs for each provider.  
  *It makes it possible to identify which providers the spending is concentrated on and the level of dependency.*

- **Effective Spend:** chart containing the sum of the Movincloud costs charged to the customer for each provider.  
  *It helps to assess the profitability obtained on every provider.*

![General](assets/images/extract/media/image243.png)

##### **“Organizational Entities” section**

This section shows charts focused on the costs generated by each organizational entity and by each project.

Organizational entities are the groupings that the tenant administrator defines in Movincloud to aggregate the spending as preferred, also across several CSPs: the aggregation stops at subsystem level and does not go into their internal detail.

In detail:

- **Org Entity Provider Cost %:** Percentage of the total provider cost, for every organizational entity.  
  *It makes it possible to see how the spending towards the providers is distributed across the organization.*

- **Org Entity Client Cost %:** Percentage of the total cost charged to the customer, for every organizational entity.  
  *It shows which organizational entities generate the most revenue.*

- **Org Project Provider Cost %:** Percentage of the total provider cost, for every project.  
  *Useful to understand which projects weigh the most on the spending towards the providers.*

- **Org Project Client Cost %:** Percentage of the total cost charged to the customer, for every project.  
  *It makes it possible to compare the projects from the point of view of the revenue generated.*

!!! info "Note"
    The figures in this section have not been updated: as of this revision there is no environment from which to take new screenshots.

##### **“Account and services” section**

The two charts show how spending is split across the providers' sub-accounts (**Sub Account Cost %**) and across cloud services (**Service Cost %**); the legend reports the cost in currency for each entry. They are used to identify the accounts and services that weigh most on spending. As shown in the figure:

![Account and services](assets/images/extract/media/image244.png)

##### **“SKUs” section**

This section shows the **Sku Costs** table, with the costs generated by each SKU.

For every SKU it reports the service category (Service Category), the price model (Price Model), the SKU name (Sku Name), the provider cost (Provider Cost).

*It allows a detailed analysis of the costs at billing-unit level and highlights any imbalance in the margins.*

![Skus](assets/images/extract/media/image246.png)

##### **“Resources” section**

This section shows the **Resource Effective Cost %** table, with the costs generated by each resource.

For every resource it reports the name (Resource Name), the provider cost (Provider Cost).

*It makes it possible to spot particularly expensive or underused resources and gives visibility on the profitability of the single resources.*

![Resources](assets/images/extract/media/image247.png)

##### **“Types and regions” section**

The three charts show how spending is split by inventory resource type (**Resource Type Cost %**), by region (**Regional Cost %**) and by billing department (**Department Cost %**); the legend reports the cost in currency for each entry.

Departments are the technical areas the CSP splits the spending of a subscription or tenancy into (for example billing, computing, insights, analytics), so the list is bound to what the provider returns. It is a more granular view than the one per organizational entity, because it goes inside the subsystem of the CSP. As shown in the figure:

![Types and regions](assets/images/extract/media/image248.png)

##### **“History” section**

The three charts show the historical trend of the spending: the daily cost of each billing account (**Historical Billing Accounts Costs**), the cost accumulated over the period (**Accumulated Billing Account History**) and the total spending of each subsystem integrated in Movincloud (**System Cloud Spend**). In the first two charts the dashed series (Forecast) are the projections, the solid ones the real costs. As shown in the figure:

![History](assets/images/extract/media/image250.png)

### Dashboard Customer

The **Dashboard Customer** menu entry opens a dedicated dashboard, with the recalculated Movincloud costs only: the effective costs received from the providers are not visible, as they are superfluous for the end customer.

Compared with the general dashboard it is more concise and is organised into the **General**, **Organizational Entities**, **Account and services**, **SKU**, **Resources**, **Types and regions** and **History** sections; the period proposed by default is the current month.

The same view is proposed to the users configured with the “LIMITED” parameter, who therefore see the recalculated costs only, also from the Dashboard entry.

![Access to the limited cost dashboard](assets/images/extract/media/image251.png)

### “Usage” dashboard

Besides the cost dashboards, in the Costs module of Movincloud the user can view a further dashboard, focused on the consumption of the inventory resources integrated into the platform.

Browsing to the **Usages** menu entry, generic and detailed information is shown on the consumption of the single integrated services/skus and of their resources. As shown in the figure:

![Opening "Usages"](assets/images/extract/media/image252.png)

#### Filters of the Usage section

The display period is chosen at the top right, as for the Costs section. At the top left, instead, more filters are available than on the cost dashboard: besides **Tags**, **Provider** and **CMP Account** there are **Resource Type**, **Cloud Service** and **Usage Sku**. The last two determine the cloud service and the SKU the charts of the page are built on.

![Filters of the costs feature](assets/images/extract/media/image249.png)

#### Overview of the data shown

##### “Sku Resource Daily Average” panel

The first chart is focused on the SKU selected as a filter by the user and shows the daily average consumed by every resource related to that specific SKU.

It is a summary chart, which tells the user which resources, for a given SKU, are on average used the most and therefore which of them could generate a higher cost.

!["SKU resource" section](assets/images/extract/media/image253.png)

##### “Skus Daily Average Usage” panel

The second chart represents the daily average consumed by every SKU of the selected cloud service.
It is a summary chart that shows the user the general consumption trend.

For every SKU, in fact, the consumption average and the unit of measure are reported, over the specified time range, to give a summary view of which of them are on average used the most and therefore which of them could generate a higher cost for the user.

!["Skus Usage" section](assets/images/extract/media/CT01.png)

##### “Skus Usage” panel

A third table reports, for every SKU of the selected cloud service, the price model (Price Model), the service category (Service Category), the SKU name, the total consumption of the period (Usage) and the related unit of measure (Unit of Measure). As shown in the figure:

![Summary panels of the Usage dashboard](assets/images/extract/media/CT02.png)

##### “Historical Sku Usage” panel

The first time chart shows the daily trend of the consumption of the specific SKU selected as a filter on the dashboard.

In the case in the figure a constant consumption over time (in hours) is highlighted, useful to the user for later analysis stages.

!["Historical SKU" section](assets/images/extract/media/CT03.png)

##### “Sku Resources Usage” panel

The second time chart shows, instead, the daily trend of the consumption of the specific sku, for every resource related to it.

This chart therefore shows the user the historical detail of the previous chart, highlighting which resources are involved in the consumption of the specific sku and to what extent.

This last chart is particularly useful to the user because it highlights which resources are actually used within a specific sku and, consequently, which of them could bring higher costs to the user or be paid for without even being used. As shown in the figure:

![Time charts of the Usage dashboard](assets/images/extract/media/image254.png)

### Customising the cost and Usage dashboards

To customise the dashboards, the [official guide](https://grafana.com/docs/grafana/latest/) can be consulted.

### Cost Management

The **Cost Management** entry makes it possible to split the spending of the tenant into cost centers and to associate a budget, with its warning thresholds, with each of them.

The section is divided into three tabs: **Overview**, **Cost Center** and **Budgets**.

The **Overview** tab is a dashboard that summarises the situation of a budget and of a cost center, both selectable at the top of the page, and is organised into the *Budget Overview*, *Cost Center Overview*, *Cloud Details* and *Resources Details* sections.

![Cost Management dashboard](assets/images/extract/media/CT04.png)

#### Cost centers

A cost center groups the resources whose spending is to be followed separately, for example a department, a project or a customer.

From the cost center list, the “Three dots” menu on the right makes it possible to open its detail (“Show”), to edit it (“Edit”) or to delete it (“Delete”); to enable or disable it, the switch in the “Active” column is used instead.

![Cost center menu](assets/images/extract/media/CT05.png)

The read-only detail is organised into the **Overview**, **Assignments** and **Budgets** tabs. From the “Three dots” menu at the bottom of the detail window, the spending analysis is opened with “Show Analytics”.

To create one, from the “Cost Center” tab start the creation with the “Create Cost Center” button and follow the three-step wizard:

1. **Basic Info** – name and description of the cost center.
2. **Assignments** – the rules by which the resources are assigned to the cost center: by tag, by resource type, by single resource or by subsystem. The criteria can be combined with each other.
3. **Review** – the summary of what has been entered, to be confirmed in order to create the cost center.

![Cost center creation](assets/images/extract/media/CT06.png)

#### Budget

A budget sets the spending amount planned for a period and warns when the spending gets close to that threshold or exceeds it.

![Budget](assets/images/extract/media/CT07.png)

The creation is started from the “Budgets” tab with the “Create Budget” button and follows a four-step wizard: **Basic Info**, **Select scope**, **Alerts** and **Review**.

![Budget creation](assets/images/extract/media/CT08.png)

In the first step the following are entered:

- The **name** and the **description** of the budget.
- The **validity** (Budget Validity): monthly (Monthly), quarterly (Quarterly) or yearly (Yearly), and the **start date**.
- The **currency** and the planned **amount**.
- The **“Allocate to cost center/tenant”** option: if it is enabled, in the next step it is possible to choose whether to assign the budget to a cost center or to the whole tenant; if it is not, the budget is not allocated.

In the **Alerts** step the warnings are defined: one or more thresholds, expressed as an amount or as a percentage of the budget, and the e-mail addresses the notification is to be sent to.

!!! note "Note"
    Besides the configured thresholds, a notification is always sent when 100% of the budget is reached.

The detail of a budget is organised into two tabs: **Overview**, with the amount, the validity and the start and end dates, and **Alerts**, where the budget consumption bar and the history of the warnings sent are shown, with date and time (Timestamp), exceeded threshold (Threshold), detected spending (Spent) and overshoot (Overshoot). From the “Three dots” menu at the bottom of the detail window, the “Force thresholds evaluation” entry runs the threshold check immediately, without waiting for the periodic one. The spending analysis is opened with “Show Analytics”.

![Budget detail](assets/images/extract/media/CT09.png)

### Reporting tools

The reporting feature, specific per feature, makes it possible to generate global reports of the information available for the various
providers; within the pages it is also possible to create files, to make sharing the information easier.

To access the feature, select the **Reports** menu entry. As shown in the figure:

![Opening the cost report](assets/images/extract/media/image141.png)

#### Available report types

The report types are proposed by the platform at creation time and may vary depending on the configuration. The ones provided for the costs are:

- **Costs Summary** – Summary of the costs, based on the selected combination of filters.
- **Costs Summary - Group By Resource** – Summary of the costs grouped by resource type.
- **Costs Details** – Detail of the costs over time, based on the selected combination of filters.
- **Costs Details - Group By Resource** – Detail of the costs over time, grouped by resource type.
- **Cost Center Summary** – Summary of the costs per cost center.
- **Budget Overview** – Overview of the budgets with the consumption detail.
- **Budget - Consumption Detail** – Detail of the budget consumption per resource and SKU.
- **FinOps Report** – FinOps report.

#### Creating a report

At the top right of the page the “New Report” button can be clicked to start the creation of a report; specifically, a modal is displayed containing the list of the available report types. As shown in the figure:

![Creating a new report](assets/images/extract/media/image142.png)

Once the report type has been selected, click the “Configure” button to state the content of the report. In the window that opens, in the “Report Data” section, it is possible to select:

- The **reference period** (Date Range), entering the start and end dates.
- One or more **providers** among those present in the system; until at least one provider is selected the subsystem list stays empty.
- One or more **subsystems** (Subsystem) to be included in the report.
- The **tags**, to include only the resources that carry the entered tag.

!!! note "Note"
    Some report types, for example “Budget Overview”, have no parameters: after “Configure” the platform simply asks for confirmation to generate the report straight away.

As shown in the figure:

![Report configuration](assets/images/extract/media/image143.png)

At this point the user can choose between two different actions:

- Create a static report that will be saved in the system.
- Schedule a recurring generation of the report.

To confirm the creation of a static report, check that “One-Shot” has been selected for the “Report type” field and click the “Submit” button at the bottom.

After a loading period, the report just generated can be seen in the list. As shown in the figure:

![List of the reports produced](assets/images/extract/media/image144.png)

##### Scheduling the report

If, instead, the automatic execution of the reports is to be scheduled, it is necessary to select “Recurring” for the “Report Type” field; in this case the window is updated to show the additional parameters for the configuration of the periodic report.

In the “Report Data” section the period is no longer stated with a single pair of dates, but by choosing one of the three modes of the **Schedule Dates Mode** field:

- **Time Period**: a period relative to the execution of the report, chosen from the “Data Period” list.
- **Last N days**: the number of days to be considered backwards from the execution of the report.
- **Fixed Dates**: fixed start and end dates.

In the “Delivery Options” section the following are stated:

- **Report’s language**: the language used in the report.
- **File format**: one or more file types to be included in the mail.
- **User E-mails**: the mail addresses the reports are to be sent to; after entering a mail address it is necessary to press “Enter” on the keyboard to confirm it, and once pressed the mail address just entered moves to the box at the bottom and the field is cleared, to allow a new mail address to be entered if needed.

In the “Schedule Options” section the following are stated:

- **Period**: how often the report is sent (Hourly, Daily, Weekly, Monthly, Yearly). Choosing **Advanced**, the “Cron Expression” field appears instead, where the cron expression is written directly. The times stated are in UTC.
- **First schedule now**: if selected, the first report is generated and sent straight away; clearing it makes the “First Schedule Date” and “First Schedule Time” fields appear, that is the moment from which the schedule becomes active.
- **Do not set end schedule date**: if selected the schedule has no expiry; clearing it makes the “End Schedule Date” and “End Schedule Time” fields appear.
- **Receive only if not empty**: if selected, the file is not sent when it contains no information. As shown in the figure:

![Parameters of the scheduled reports](assets/images/extract/media/image145.png)

Once all the parameters have been configured the “Submit” button becomes clickable; click it to confirm and, after a loading period, the report just generated can be seen in the list.

![List of the reports produced](assets/images/extract/media/image144.png)

##### List of the scheduled reports

To view the list of the scheduled reports, select the “Scheduled” tab at the top left of the reports page. As shown in the figure:

![List of the scheduled reports](assets/images/extract/media/image146.png)

On this page there is the list of the scheduled reports present in the system with their information. For every result it is possible, by clicking the “Three dots” button on the right, to perform four operations:

- View the last report generated.
- Edit the settings of the schedule; it is not possible to change the selected providers or subsystems.
- Enable or disable the schedule, to suspend the sending temporarily without losing the configuration.
- Delete the schedule to stop the e-mails being sent. As shown in the figure:

![Editing a schedule](assets/images/extract/media/image147.png)

##### Using the reports

Clicking the row of a static report, or using the “Show report” button available for the scheduled reports, opens the detail page of the selected report.

Within the page there are, at the top, the total provider costs (“TOTAL COSTS”), the total Movincloud costs (“TOTAL CMP COSTS”) and the reference period of the report and, below them, the summary table of the data. On the right there are two buttons: “PRINT” and “EXPORT”.

Clicking the “PRINT” button, a print preview modal appears. To print the report, click the “Print” button at the bottom right; the printing then starts.

Clicking the “EXPORT” button, the report can be exported in “.csv”, “.json” or “.pdf” format.

To go back to the “Ready” tab, click the “CLOSE” button at the bottom right, or the left-pointing arrow at the top left, next to the title of the report.

![Report details](assets/images/extract/media/image148.png)
