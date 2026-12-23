# Tokens for Custom Reporting

## Introduction
When creating custom reports or custom graphs, you can use special tokens in your query. These are evaluated during the generation of the report or graph to make sure that your report is dynamically limited to the specific context the user is in when they run the report. These are listed below.

You do not have to use these tokens. You can hard code a report to query only against a specific value that the token would return dynamically (eg set the ProjectId to 1 rather than to the current ProjectId of the product the user is in). You can also exclude that part of the query entirely, so that the report will include all the items in the entire system, with no restriction by a token / that field.


## Available Tokens

- **${ProjectId}**: limits the data to items in the current product only (a "product" in the tool is referred to as a "Project" in the database)
- **${ProjectGroupId}**: limits the data to items in the current program (a "program" in the tool is referred to as a "ProjectGroup" in the database)

    - when used for a product-level custom report it will show all artifacts in each product of the current program (the program that the current product is in) 
    - when used for a porgram-level custom report it will show relevant artifacts for the currently selected program

- **${ReleaseId}**: limits the data to a specific single release (selected via a dropdown)
- **${ReleaseAndChildIds}**: limits the data to a specific release and all of its 'active' children (selected via a dropdown)

## More details about ${ReleaseId}
This token limits the data to the release selected in the release dropdown. For custom graphs this is the dropdown on the main reporting page. For custom reports, this dropdown is shown at the bottom of the report configuration page in a section called "Custom Section Filters". 

If "All Releases" is selected, custom graphs/reports using this token display no data. If a specific release is selected, then the graph will display data for that release only.

Example query:

``` sql
select R.EXECUTION_STATUS_NAME, COUNT (R.TEST_RUN_ID) as COUNT
from SpiraTestEntities.R_TestRuns as R
where R.PROJECT_ID = ${ProjectId} and R.RELEASE_ID = ${ReleaseId}
group by R.EXECUTION_STATUS_NAME
```

## More details about ${ReleaseAndChildIds}
This token limits the data to the selected release **and to that release's active child sprints and phases**.

!!! note "Important: What counts as a 'child'?"
    `${ReleaseAndChildIds}` only retrieves **active child sprints and phases** (internally referred to as iterations). It does **not** include child **Major Releases** or **Minor Releases**.

    An "active" release, sprint, or phase is one with a status of **Planned**, **In Progress**, or **Completed**.

* If **All Releases** is selected, data for all active releases in the current product will be returned. For example, if your custom graph shows requirements by release with "All Releases" selected, the graph will show any requirement with an active release set on the release field (which matches the list of releases in the release dropdown). In other words, requirements with no release set will not be included.
* If a **specific release** is selected that does not have any active child sprints or phases, data for that release only will be returned.
* If a **release with active child sprints or phases** is selected, data for that release and all of its active child sprints and phases will be returned. Child major or minor releases nested under the selected release are excluded.

Example query (note the use of **"in"** before the token): 

``` sql
select R.EXECUTION_STATUS_NAME, COUNT (R.TEST_RUN_ID) as COUNT
from SpiraTestEntities.R_TestRuns as R
where R.PROJECT_ID = ${ProjectId} and R.RELEASE_ID in {${ReleaseAndChildIds}}
group by R.EXECUTION_STATUS_NAME
```
