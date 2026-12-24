# Jira Integration FAQ (SpiraPlan / SpiraTeam DataSync)

## Setup and Connection

### What do I put in the "Jira URL" field?

The base URL of your Jira instance, e.g., <https://mycompany.atlassian.net>.

**Quick check:** Pasting that URL into a browser should bring up the Jira login page. If it does not, it is not the correct base URL.

### What goes in "Jira Login"?

Your Atlassian Cloud login, which is typically your email address (e.g., myname@mycompany.com).

### Why is the password field labelled "Jira API Key"?

Because it expects an **Atlassian API token, not your account password**. Generate a token in your Atlassian account security settings and paste that value here. Using an account password is the single most common connection mistake.  
**Note:** You must be a Jira Administrator to create this token. 

### Can I use an Atlassian service account (scoped token) for the sync?

**Not currently.** Atlassian service accounts authenticate through a different API endpoint than normal user accounts, and the Jira Cloud plugin only works with the API token of a **standard Atlassian user account**.

Use a dedicated regular user that can read and write issues in every synced project. Support for service accounts is logged as an enhancement (**IN:13173**) and is not scheduled.

### How often does the sync run?

The DataSync service polls on a fixed interval. The default is **10 minutes** (PollingInterval = 600000 ms in datasyncservice.exe.config for the on-premise DataSync engine). Changes will not appear instantly; wait a polling cycle before assuming something is broken.

*Note:* The configuration value represents the **delay between cycles**, not a limit on how long a cycle takes. Do not set it below **3 minutes** for [configurable setup](https://spiradoc.inflectra.com/External-Bug-Tracking-Integration/Setting-up-Data-Synchronization/#:~:text=PollingInterval:) - going lower does not speed up the process and risks Jira refusing the connection due to Atlassian's API rate limits (HTTP 429), especially when other tools also use the same Jira instance. A single cycle typically consists of a few minutes of processing plus the idle gap (e.g., ~4 minutes executing + 3 minutes idle ≈ a 7-minute effective interval), so a change can take up to ~25 minutes to appear on a busy instance. That delay is normal.

### Why is the first sync so slow (hours), and later ones fast?

This is expected behavior. The **initial** sync after setup - or after any **Reset Sync** (especially "All Time") - pulls a large backlog through the rate-limited Spira↔Jira channel, which can take several hours. Once the initial cycle completes, steady-state cycles should only take minutes.

If a routine (non-reset) cycle still takes hours after the initial load, investigate the cause (often too many flat releases or duplicate-release churn; see the performance section below).

### The service seems to ignore PollingInterval and syncs constantly

* **Symptom:** With PollingInterval = 600000 (10 min) set, the Event Log shows a **new full cycle every 10–15 seconds** continuously - almost always "Found 0 new incidents / issues" - generating hundreds of thousands of log entries and logins per day. This strains the application server and can make the Event Log so large that its cleanup times out and rolls back, significantly slowing Spira. It typically occurs with **many project syncs on one engine** (e.g., 27 projects).

* **Fix:** If you observe runaway cycling that does not honor the configured interval, contact Inflectra support with your plugin version and sync count. This indicates the engine is not applying the interval, and the fix must be applied engine-side (keep the plugin current).

* **Reducing Log Noise:** Most entries are informational ("Starting…", "Found 0 new…"); consult support to determine if the log level can be lowered for your engine while the backlog clears.

### The on-prem sync doesn't restart cleanly after a server reboot

When the DataSync service runs on its own server and that server reboots, the sync may not resume properly even though the service is configured to start automatically. If server reboots are routine, verify that the **SpiraPlan Data Sync Service** is set to **Automatic (Delayed Start)** and confirm that it reconnects after a reboot.

## Check with your Jira Administrator

Most Jira DataSync setup steps need someone with Jira administrator rights. If you're not a Jira admin, send this section to yours before setup, or when one of the errors below appears. 

Each item says what to ask for and why. 

### What to ask for before setup

* A dedicated sync user with an API token. Create a regular Atlassian user for the sync only, for example Spira DataSync, and give it an API token, not a password. Atlassian service accounts (scoped tokens) aren't supported. Why: the sync signs in with this user, and every change it makes is easy to trace.

* Project permissions for that user, in every synced project. Grant these in each project's permission scheme, ideally through a project role such as Spira DataSync Service:

| Permission | Needed for |
| :---- | :---- |
| Browse Projects | Always (checked at startup) |
| Create Issues | Always (checked at startup) |
| Edit Issues | Updating issues |
| Transition Issues | Status changes |
| Add Comments | Comment sync |
| Create Attachments | Attachment sync |
| Link Issues | Issue links |
| Administer Projects | Only if releases/versions sync |

Why:   
- Global Jira permissions aren't used.   
- Each project needs its own grant.   
- Jira administrator rights aren't required.

1. **Membership of each synced project.** Add the sync user to every Jira project being synced. Why: otherwise a new integration fails straight away with The value '\<KEY\>' does not exist for the field 'project'.  
2. **The Rank field set to Optional.** In the field configurations for the synced projects, make Rank optional on both the Create and Edit screens. Why: otherwise Jira rejects updates with ER122 … (400) rankBeforeIssue / rankAfterIssue: expected Object.  
3. **No unmapped required fields on Create.** Any field that's required when creating an issue, other than Issue Type and Summary, must be made optional or given a default. Otherwise it has to be mapped in Spira. Why: Jira refuses to create the issue, and the incident never gets a Jira ID.  
4. **Assignable users.** Grant Assignable User in the permission scheme to the users who own synced items. Why: otherwise creates fail with The default assignee does NOT have ASSIGNABLE permission.  
5. **Visible email addresses, or the users' Jira account IDs.** Make user email addresses visible in the profile Contact settings. If that's not allowed, share each user's Jira account ID so users can be mapped manually. Why: without this, users can't be matched, and Owner, Detected By and Created By fall back to the sync user.  
6. **Workflow transitions that allow the mapped status changes.** Make sure the Jira workflow lets the sync user move issues between every status in the status mapping, with no conditions blocking that user. Why: otherwise status changes are skipped (warning WR119) or statuses revert.  
7. **A company-managed (classic) project.** Team-managed (next-gen) projects aren't officially supported. Use company-managed projects only for sync to work properly.

### Jira Server / Data Center only

10. Make sure API authentication is allowed.   
    Allow basic authentication for REST API calls, or issue a Personal Access Token for the sync user.   
    Why: otherwise the sync fails with 403 … AUTHENTICATION\_DENIED.

### When an error shows up later

If the Event Log shows one of these, it usually needs your Jira admin:

| Message in the Event Log | Ask your Jira admin to check |
| :---- | :---- |
| ER12 Unable to connect to JIRA project | Item 2 (project permissions) |
| ER122 … rankBeforeIssue | Item 4 (Rank optional) |
| ER122 … do not have permission to create versions / ERRL1 | Administer Projects, item 2 |
| (403) … no link issue permission | Link Issues, item 2 |
| (403) … browse users and groups | Sync user permissions, item 2 |
| ASSIGNABLE permission | Item 6 |
| Unable to locate mapping entry for Jira user … | Item 7 (email visibility) |
| WR119 no matching transition | Item 8 (workflow) |
| (429) Too many requests | Atlassian rate limits on the instance |

## Field and Type Mapping

### What is the "Jira Special Fields" box for?

Optional mapping of additional Jira custom property IDs, entered as a comma-separated list **in this exact order**: Severity, Estimate Points.

*Example:* 10033,0

* Use 0 to skip a field while preserving positional order (e.g., 0 for Severity, and an ID for Estimate Points).

* Enter **timetracking** to enable Time Tracking field syncing.

### How do I control which Jira issue types sync as what?

Three separate fields, each accepting a comma-separated list of Jira issue-type IDs:

* **Task Types:** Issue types synced with Spira **tasks** (e.g., 10000,10006).

* **Requirement Types:** Issue types synced with Spira **requirements** instead of incidents (e.g., 10001,10004,10005).

  * No Tasks module (SpiraTest)? Jira Tasks can still sync, as requirements:

  * Add the Jira Task and Sub-task issue-type IDs to Requirement Types in the plugin configuration.

  * Create matching requirement types in Spira and map them to those Jira issue types.

  * Jira Tasks and Sub-tasks then sync as Spira requirements of the mapped types. With Sync Epic/Story hierarchy on, Sub-tasks are expected to appear under their parent requirement. This hierarchy behaviour has not been tested yet.

* **Types to Skip:** Issue types excluded from sync entirely (e.g., 10007,10008).

*Note:* Any item not designated as a Task Type, Requirement Type, or skipped defaults to, syncing as a Spira **incident**. If a Jira issue type is not mapped to a Requirement (such as Epic, Story, or Feature), a Task (such as Task or Subtask), or configured to be skipped, it will automatically sync to Spira as an Incident. 

### What does "Sync Mode" do?

Controls how synchronization operates. Leave this field blank to use the default mode.

**Primary Modes:**

* Bidirectional

* NoRequirements

* NoIncidents

* Complete

**Additional Comma-Separated Options:**

* NoAttachments  -  Disables attachment synchronization between systems.

* createReleasesOnly  -  Prevents version/release updates across systems; only creates new ones.

*Examples:* NoRequirements,NoAttachments,createReleasesOnly or NoAttachments,createReleasesOnly (when using default mode).

### Are Jira "team-managed" / "next-gen" projects supported?

No. DataSync supports only **classic (company-managed)**, while **team-managed / next-gen** Jira projects are not supported due to caveats specific to team-managed projects. Here are two of those:

> 1. **Locating status/type IDs is more complex:** Team-managed projects do not expose workflows in the standard way, meaning status IDs cannot be read directly from project settings. Use the **Jira Configuration Helper** tool to list the issue-type and status IDs for that specific project. Select the IDs that belong to your project, as large instances will list statuses across all projects.

> 2. **rankBeforeIssue / rankAfterIssue: expected Object (ER122, 400):** This Rank-field error most frequently occurs in team-managed projects when using Bidirectional/Complete mode. (See the ER122 entry under Error Codes for resolution details: configure your Jira admin to make the **Rank** field optional on Create and Update screens, and ensure **Priority** is mapped and populated).

If a new integration to a next-gen project fails immediately with The value '\<KEY\>' does not exist for the field 'project' (400), the **sync user is not a member of that Jira project**. Add the user to the project and run the sync again.

### Why doesn't the Jira "Component" field come across?

Spira does not automatically generate components from Jira. To proceed with components mapping:

> 1. [Create the components in Spira](https://spiradoc.inflectra.com/Spira-Administration-Guide/Product-Planning/#edit-components) first (**Product Admin → Planning → Edit Components**, as a Product Owner).

> 2. [Map each component](https://spiradoc.inflectra.com/External-Bug-Tracking-Integration/Using-SpiraTeam-with-Jira-Cloud/#component) to its Jira counterpart on the data mapping page.

> 3. *Note:* Only explicitly mapped values will sync. 

Components sync when a Jira issue is modified. For existing items, make a minor edit in Jira (such as adding a comment) or assign the component manually in Spira.

### Severity, Estimate Points, Due Date, and Reporter: how do they sync?

* **Severity / Estimate Points:** Enter the Jira custom-field IDs in **Jira Special Fields** (\<severity id\>,\<estimate id\>, entering 0 to skip one). If Estimate Points do not align with Jira story points, check this field first.

* **Due Date:** Syncs exclusively as a custom property on **requirements**, and only from Jira to Spira. It cannot be mapped for incidents.

* **Reporter / Detected By:** Not mapped via custom properties. Entering reporter into property mappings has no effect; it is controlled exclusively through **user mapping**.

### 

### What is "Link Type"?

Specifies either the name of a single Jira issue link type, or left blank.

* Enter a valid issue-link name to create links between Jira issues based on associations between Spira incidents and/or requirements.

* Leave blank to disable link creation entirely.

### What do the on/off options do?

* **Skip Comments:** When enabled, new comments will not sync in either direction (per Sync Mode). Existing synced comments are **not** removed when toggling this option.

* **Auto-Map Properties:** Attempts to map standard and custom property values between Spira and Jira automatically based on exact name matches. Non-matching values can still be mapped manually.

* **Sync Epic/Story hierarchy:** When enabled, Spira requirements reflect the Epic→Story hierarchy defined in Jira.

* **Use Plain Text:** When enabled, rich-text formatting is stripped and converted to plain text during bidirectional sync. When disabled, rich-text formatting is preserved, and updates flow only from the artifact's native system.

## Troubleshooting

### The sync connects but nothing happens / no issues come across

* Confirm that you have waited a full polling cycle (default: 10 minutes).

* Review issue type mappings: Any issue type not explicitly mapped as a Task Type or Requirement Type, not syncing as an incident by default, or placed in **Types to Skip** will not appear.

* Confirm the plugin is enabled for the specific product/project.

### Authentication fails / "cannot connect to Jira"

* Verify that you entered an **API token** rather than your user password in the "Jira API Key" field.

* Verify that "Jira Login" matches the Atlassian account email address tied to that API token.

* Verify that the "Jira URL" opens the standard Jira login page when accessed in a web browser.

### Spira side won't connect

The DataSync service authenticates to Spira via SOAP using the WebServiceUrl, Login, and Password values. Fresh installations include placeholders (e.g. Login = fredbloggs, Password = PleaseChange, WebServiceUrl = http://localhost//SpiraPlan). 

We do not recommend using any existing account registered to a regular user, but rather create a new, dedicated login to serve as a DataSync account with valid credentials and ensure that the URL points to your Spira instance. 

### "There was no endpoint listening at …/SoapService.svc"

This error indicates a connection failure on the **Spira side**, not Jira. Common causes include:

> 1. A **double slash** in the WebServiceUrl within datasyncservice.exe.config (e.g., …/SpiraPlan//Services/…). Correct it to use a single slash.

> 2. The **Spira API/SOAP endpoint is down or unreachable**. Confirm …/Services/v7\_0/SoapService.svc is responding (an IIS application pool failure can take the endpoint offline while the web interface remains accessible). Check whether a local **HTTP proxy** is misrouting outbound requests away from the Spira endpoint.

### Comments or attachments aren't syncing

* **Comments:** Ensure the "Skip Comments" option is disabled. Keep Skip Comments disabled to ensure ongoing comment sync. Note that this setting applies to new comments going forward.  

* **Attachments:** Ensure NoAttachments are not present in the Sync Mode setting.

* **Attachments:** Attachments are only added once and never updated. If a file changes on either side but keeps the same name, the plugin skips it because it matches an existing filename. Edits made after the initial sync do not carry over. This is due to API limitations in Jira and Spira and is not supported. 

* **Title-only incident sync:** If an incident syncs to Jira with only its Title (Description and comments missing), check for a **duplicate custom-property mapping** (two Spira custom properties mapped to the same Jira custom field ID). This conflict halts field synchronization for affected items. (When two Spira custom properties map to the same Jira field ID, the plugin tries to add the same key twice. That raises an item with the same key that has already been added. For single-select list properties, the code checks first. It logs a warning (code 39, "already used by another field") and skips the duplicate. For any other property types (text, number, multi-list, date and the severity mapping) the plugin throws the error.) Remove duplicate mappings and reset the sync back to a point prior to item creation.

* **Incident not created or updated in Jira:** An item with the same key has already been added

If a Spira incident is missing in Jira, or its update isn't pushed, and the Event Log shows an error such as Error Adding … Incident … to JIRA: An item with the same key has already been added (code 13a for new incidents), check for a duplicate custom-property mapping: two Spira custom properties mapped to the same Jira custom field ID.

How the plugin handles it:

* **Single-select list properties:** the plugin checks first. It logs warning 39 (Unable to set a value on JIRA custom field … because it is already used by another field) and skips the duplicate property. The item still syncs.  
* **Other property types** (text, number, multi-list, date) and the Severity mapping have no such check. The plugin tries to add the same key twice and throws the error above. The incident is not created or updated in Jira. Other items in the cycle continue.

**To fix it:**

* Remove the duplicate mapping so each Jira custom field ID is used by only one Spira custom property.  
* Reset Sync back to a point before the affected items. The cycle itself succeeds, so failed items are not retried automatically.

### Incidents created in Spira don't auto-create in Jira (Jira ID never populated)

* **Symptom:** Sync only functions when a Jira issue is created manually and its key is entered into the Spira incident's Jira ID field; items created in Spira do not generate Jira issues automatically.

* **Resolution Steps:**

  1. **Check for required fields on the Jira Create screen:** If the Jira project requires fields that the plugin does not provide (e.g., a mandatory custom field), Jira rejects the creation request and captures this as *ER122 Web Exception Error calling JIRA REST API: '\<.NET message, e.g. The remote server returned an error: (400) Bad Request.\>'* . The plugin populates Issue Type and Summary by default; other mandatory fields must be made optional on Create, or mapped/assigned defaults. Check the Spira Event Log for creation errors at the time of synchronization.

  2. **Verify assignable user permissions:** If the log shows "The default assignee does NOT have ASSIGNABLE permission OR Unassigned issues are turned off", Jira is rejecting the assignment. In Jira's project permission scheme, grant **Assignable User** permissions to the mapped user (and verify the sync account can create and assign issues). Review the Spira Owner → Jira user mapping and re-run the sync.

### Rich-text fields look wrong after syncing

Review the **Use Plain Text** setting. When disabled, updates only flow from the artifact's source system (where artifact first created); edits made in the destination (where item was synchronized) system may not render or update as expected.

### Issue links aren't being created

Verify that the **Link Type** field contains a valid Jira issue link type name. If left blank, link creation is intentionally disabled.

### Links to Jira issues aren't created even though Link Type is set** **(error (403) Forbidden.No Link Issue Permission for issue 'JiraID-XY'. )

* The **Link Type** value is case-sensitive (e.g., Relates functions correctly; relates fails).

* The sync user account must have the **Link Issues** permission in the Jira project permission scheme.

* In Default mode, Jira links are established only during the incident's **initial synchronization**. Linking an existing, already-synced incident in Spira does not create a retroactive Jira link.

### The sync suddenly fails with "(410) Gone … migrate to /rest/api/3/search/jql"

Atlassian deprecated and removed legacy Jira search API endpoints. Older plugin builds will fail each cycle with ER24 wrapping (410) Gone ("The requested API has been removed").

To resolve:

> 1. Stop the DataSync service.

> 2. Replace the plugin DLLs with current builds matching your Jira configuration (Cloud vs. Server/Data Center).

> 3. Right-click and **Unblock** each newly copied DLL (including Newtonsoft.Json.dll).

> 4. Restart the service.

*Note:* Cloud-hosted engines are updated by Inflectra. Plugin version 8.0+ requires Spira 8.10 or higher.

### The sync stops or won't start after on-prem Spira upgrade (nothing in the Event Log)

Perform the following checks:

> 1. **Unblock DLLs:** Check JiraDataSync.dll and Newtonsoft.Json.dll in …\\SpiraPlan\\DataSync, ensuring they are unblocked in their file properties and match standard naming conventions.

> 2. **Restart the DataSync service:** Often clears stale process states.

> 3. **Reapply configuration edits:** The Spira upgrade installer overwrites datasyncservice.exe.config and can overwrite customized DLLs. Always maintain backups of your working DLLs and configuration files to restore post-upgrade.

### The Jira Configuration Helper connects but lists no projects or fields

* Verify you are authenticating with an **Atlassian API token**, not a password. Passwords may pass the initial connection check but return empty data sets.

* API tokens configured with overly narrow permission scopes may connect without returning project records. Generate a standard token with complete scopes.

* Atlassian service-account tokens use a different endpoint and are unsupported.

###  **Some Jira items never arrive when Sync Mode includes createReleasesOnly**

A known issue in older plugin versions caused specific Jira artifacts to be skipped when createReleasesOnly was present in Sync Mode.

*Workaround:* Temporarily switch **Sync Mode** to **Default**, allow the sync to cycle, and verify if items populate. Upgrade to the latest plugin build to resolve permanently.

### A custom field won't sync, or the log says "Number value expected as the Project Sprint id"

Troubleshoot in the following sequence:

* **Field types must match exactly:** A Jira version picker (single-select) requires a Spira custom property of type **Release**; a Jira text or list field requires a Spira Text or List property. Mismatched types prevent synchronization (see WR06 under Warning Codes). Recreate the Spira property with the matching type, re-map it, and click **Reset Sync**.

* **List properties:** Map the property itself to the numeric **External Key** retrieved from the Jira Configuration Helper, but map the individual list **values** by their exact option title (name), not by numeric ID.

* **Jira's board-based Sprint field** (often customfield\_10020): This is not a project version and cannot be mapped to Text or Release properties.   
  Mapping it to Text results in ER122 … (400) … Number value expected as the Sprint id, since only project-based version standard fields are supported.

* **Jira's native Parent field:** This cannot be mapped as a custom property. Text properties cannot store it and will remain empty. Enable **Sync Epic/Story hierarchy** instead.

### How do I diagnose a failure in detail?

Every coded error and warning corresponds to an Event Log entry. Always inspect the entire log message rather than relying solely on the code prefix.

* **Cloud-hosted:** Inspect logs via Spira **Admin → Event Log**. Review all log entries rather than only the filtered view on the Data Synchronization page.

* **On-premise service:** The DataSync service writes to the **Windows Event Log** under the source **"SpiraPlan Data Sync Service"** (EventLogSource in datasyncservice.exe.config), in addition to Spira's internal Event Log.

For advanced diagnostics on-premise, set TraceLogging to True in datasyncservice.exe.config and restart the service to capture verbose trace output. Return this setting to False once troubleshooting is complete to prevent excessive log file growth.

## Configuration Reference: Fields at a Glance

| Field | Purpose | Example |
| :---- | :---- | :---- |
| **Jira URL** | Base URL of the Jira instance | <https://mycompany.atlassian.net> |
| **Jira Login** | Atlassian login email address | myname@mycompany.com |
| **Jira API Key** | Atlassian API token (not account password) | [API\_TOKEN\_STRING] |
| **Jira Special Fields** | Custom property IDs for Severity, Estimate Points; timetracking | 10033,0 |
| **Task Types** | Jira issue type IDs mapping to Spira tasks | 10000,10006 |
| **Requirement Types** | Jira issue type IDs mapping to Spira requirements | 10001,10004,10005 |
| **Types to Skip** | Jira issue type IDs excluded from sync | 10007,10008 |
| **Sync Mode** | Direction/scope of sync plus optional behavior flags | NoRequirements,NoAttachments |
| **Link Type** | Jira issue link type name (leave blank to disable) | Relates |
| **Skip Comments** | Disables synchronization of new comments | Yes / No |
| **Auto-Map Properties** | Automatically maps property values by matching names | Yes / No |
| **Sync Epic/Story hierarchy** | Reflects Jira Epic→Story hierarchy in Spira | Yes / No |
| **Use Plain Text** | Strips rich text formatting during bidirectional sync | Yes / No |

## Minimum Jira Permissions (Least Privilege)

### Does the Jira service account need to be a Jira administrator?

No. The account only requires **project-level** permissions within each synced project (KB996). Configure these via the project permission scheme:

| Jira Permission | Required | Usage Context |
| :---- | :---- | :---- |
| **Browse Projects** | **Mandatory** | Reading project structures, issues, statuses, and field metadata |
| **Create Issues** | **Mandatory** | Creating Jira issues from Spira artifacts |
| **Edit Issues** | Conditional | Updating existing issues during subsequent sync cycles |
| **Transition Issues** | Conditional | Synchronizing status workflow changes |
| **Add Comments** | Conditional | Synchronizing comment threads |
| **Create Attachments** | Conditional | Synchronizing attachments |
| **Link Issues** | Conditional | Creating cross-issue associations |
| **Administer Projects** | Releases Only | Creating and updating Jira project versions |

*Startup Check:* **Browse Projects** and **Create Issues** are validated when the plugin initializes. If either permission is missing, the plugin fails immediately. Remaining permissions are validated dynamically as their respective operations execute.

| Permission removed | What the Event Log shows |
| :---- | :---- |
| *Browse Projects* | ER12: Unable to connect to JIRA project \<KEY\>, please check that the JIRA login '\<login\>' has the permissions to access this project. The sync fails for that project. |
| *Project membership* | (400) The value '\<KEY\>' does not exist for the field 'project' |
| *Link Issues* | (403) Forbidden with No Link Issue Permission for issue '\<KEY\>'. Exact text unconfirmed (ticket 11854). |
| *Administer Projects (release sync)* | ERRL1 / You must have global or project administrator rights in order to modify versions. KB996 says a single warning is logged and other artifacts keep syncing. |
| *Browse users and groups* | (403) … You do not have permissions to browse users and groups |

### Which permission do I need for release/version sync?

**Administer Projects**, scoped strictly to projects that sync releases. Jira requires this privilege to create or modify project versions.

If security policies prohibit granting this, use the createReleasesOnly sync mode. Without this permission, the plugin logs a warning and proceeds with syncing other entities.

### What is the recommended permissions setup?

Create a custom Jira project role (e.g., Spira DataSync Service), grant it the operational permissions listed above within the shared permission scheme, and add the sync service account to that role across all relevant projects.

## Error Codes

Coded errors are logged to the Spira Event Log prefixed by the plugin instance identifier (e.g., [JiraDataSync#1] or [JiraServerDataSync#3]). The message text is the definitive reference for troubleshooting; the numeric identifier following ER tracks internal operation points.

### ER12  -  Unable to connect to JIRA project

* **Message:** Unable to connect to JIRA project \<KEY\>, please check that the JIRA login '\<login\>' has the permissions to access this project

* **Meaning:** The configured Jira user cannot access the target project key.

* **Resolution:**

  * Verify that the account specified in **Jira Login** matches the user account named in the log message.

  * Confirm that the account exists in Jira and possesses **Edit** permissions for issues and releases **within that specific project**. The Jira DataSync does not inherit global Jira administrative permissions.

### ER24  -  General error (wraps underlying failure)

ER24 is a general wrapper exception; inspect the accompanying message details:

* **ER24: General Error: You do not have permission to view this information.**  
  The sync account lacks rights to access artifact mapping data. Assign the sync user **Product Admin / Product Owner** permissions within the target Spira product.

* **ER24: General Error: Web Exception … (401) Unauthorized.**  
  Jira rejected the REST call. Confirm the Jira login email and API token are valid and that the account is not locked. For Jira Server, verify that REST API token authentication is allowed (KB464).

* **ER24 appearing intermittently before clearing:**  
  Indicates an intermittent network timeout or dropped connection between the DataSync engine and Spira. If subsequent runs succeed, no action is required.

* **ER24: General Error: Unable to read data from the transport connection: An existing connection was forcibly closed by the remote host**  
  Jira Cloud dropped the connection (tracked under **IN:13532**). If transient errors cause items to be skipped, perform a single targeted Reset Sync rather than repeated continuous resets.

### ER73  -  Unable to locate incident mapping entry for issue status

* **Message:** Unable to locate incident mapping entry for issue status [X] in SpiraTest project [Y]

* **Meaning:** An incoming Jira issue contains a status that has not been mapped to an equivalent Spira incident status.

* **Resolution:** Under **Administration → Integration → Data Synchronization**, open the Jira plugin mappings for the product, navigate to the status mapping section, and map the Jira status value from the error to a Spira incident status. If the status belongs to an issue type that should not sync, add that type to **Types to Skip**. Status mapping acts as a translation map, not an ingest filter.

### ER74  -  Unable to locate incident mapping entry for issue type

* **Message:** Unable to locate incident mapping entry for issue type \<Type\>

* **Meaning:** An incoming Jira issue has an issue type with no defined mapping in Spira. This frequently occurs when a Jira issue is converted to an unmapped type (e.g., Task, ID 10005) after initial sync.

* **Resolution:** Add an explicit mapping for that issue type, or add the issue type's numeric ID to **Types to Skip**.

### ER122  -  Web Exception calling the JIRA REST API

Indicates the Jira REST API returned an HTTP 4xx or 5xx client/server error. Review the error details:

* **(404) Not Found  -  Project with key '\<KEY\>' either does not exist or you do not have permission to create versions in it.**  
  The External Key configured in Spira is incorrect or the user lacks project access. Ensure the **External Key** is the project prefix (e.g., DEMO for issues identified as DEMO-1234).

* **(400) Bad Request  -  "rankBeforeIssue":"expected Object" / "rankAfterIssue"**  
  Jira rejected a write operation because the **Rank** field (commonly customfield\_10400) is configured on the Create/Edit screens. Set the Rank field to **Optional** across all relevant field configurations. Confirm the standard **Priority** field is mapped and contains a value.

* **(400) Bad Request  -  A version with this name already exists in this project.**  
  The plugin attempted to create a version that already exists in Jira. Associate the existing Spira release with the Jira version by adding the Jira Version ID to the Spira release's Jira ID field.

* **(400) Bad Request  -  invalid date for field 'updated'**  
  Typically triggered by Daylight Saving Time transitions. Perform a **Reset Sync**.

* **(400) Bad Request  -  You must have global or project administrator rights in order to modify versions.**  
  The sync user lacks the **Administer Projects** permission in the target Jira project.

* **(400) Bad Request  -  You can't add a version that's been archived…**  
  A Spira release is mapped to an archived Jira version. Unarchive the version in Jira to proceed.

* **(400) Bad Request  -  Number value expected as the Sprint id**  
  A Jira board Sprint field has been mapped to a Spira property. Remove the mapping.

* **(404) Not Found for an individual issue:**  
  The Spira mapping references a Jira issue that was deleted, moved, or archived. Delete the corresponding Spira artifact or clear its external mapping.

* **(403) Forbidden (HTML response page on Jira Server):**  
  Jira Server is rejecting the authentication headers (see Jira Server section).

### ERRL2  -  Error while processing a Jira Release/Version

* **Message:** While processing Jira Version '\<id\>': Object reference not set to an instance of an object.

* **Meaning:** A required field on the Jira version was null or missing. The most frequent cause is a Jira version lacking a **Start Date**.

* **Resolution:** Assign a **Start Date** to the affected Jira version.

### ERRL1  -  Error while processing a Spira Release

* **Message:** While processing Spira Release RL:\<n\>: Web Exception Error calling JIRA REST API: … (400) Bad Request with You must have global or project administrator rights in order to modify versions.

* **Meaning:** The plugin attempted to create or modify a Jira version for a Spira release without sufficient permissions, halting release sync.

* **Resolution:** Choose one of the following:

  * Grant the sync account **Administer Projects** permissions in the Jira project.

  * Add createReleasesOnly to **Sync Mode** to prevent the plugin from modifying existing Jira versions.

  * Create the version manually in Jira, then enter its ID into the Spira release's **Jira DataSync ID** field.

*Note:* If the sync process is frozen in a "Running" state, disable the plugin (**Active = No**), save, wait one minute, re-enable (**Active = Yes**), and perform a **Reset Sync**.

### ER81 / ER92  -  "Nullable object must have a value"

* **Message:** ER81: [PR\<n\>] Error Inserting/Updating JIRA Issue \<KEY\> in SpiraTest: Nullable object must have a value. (ER92 indicates the same error on an artifact synced as a requirement).

* **Meaning:** A mapped custom Date field is optional in Jira and empty on the target issue, causing an unhandled null exception during field processing.

* **Resolution:** Upgrade the DataSync plugin to version **8.7** or higher. Alternatively, unmap the custom Date property or ensure the field is populated on all Jira issues.

### ER76 / ER80  -  Spira rejects a Jira issue (Validation Fault)

* **Message:** ER76: Error Adding Jira issue \<KEY\> to SpiraPlan (Validation Fault: Custom\_12=The field 'Release' requires a value.) (ER80 indicates the same error on updates).

* **Meaning:** A custom property is marked as **Required** within Spira, but the incoming Jira issue contains no value for that field.

* **Resolution:** Choose one of the following:

  * Map a Jira field to the required Spira property and verify it is populated on Jira items.

  * Set the Spira custom property to optional (**Administration → Template → Custom Properties**).

  * Configure a default value for that property on the workflow's initial transition.

### General Errors Without Error Codes

| Error Message | Meaning | Resolution |
| :---- | :---- | :---- |
| Value was either too large or too small for an Int32. | A Jira issue ID exceeds 2147483647 (Int32 max). | Upgrade Spira and the DataSync plugin to versions supporting 64-bit integers. |
| Web Exception … (403) Forbidden. (at GetPermissions) | Jira account rejected via REST API authentication. | Switch from password authentication to an Atlassian API token. |
| (403) Forbidden … "You do not have permissions to browse users and groups" | The sync account cannot view directory metadata. | Grant the **Browse users and groups** global permission in Jira. |
| (403) … no link issue permission | Missing link permissions when creating associations. | Grant **Link Issues** permissions in the Jira project permission scheme. |
| (404) Not Found … "Issue Does Not Exist" (at GetCreateMetaData) | Jira Server 9.0+ removed the /createmeta endpoint. | Upgrade to the updated JiraServerDataSync.dll (KB687). |
| (404) Not Found … \<!DOCTYPE html\> … "Oops…" | Invalid Jira base URL (returned HTML instead of JSON). | Verify the Jira URL contains no trailing slash and paths like /login.aspx are removed. |
| The remote name could not be resolved: '\<host\>' | DNS failure resolving the Jira host. | Check network routing, internal DNS, and outbound firewall rules. |
| The underlying connection was closed | Network drop while communicating with Jira Cloud. | Review outbound firewall rules and proxy inspection configurations. |
| Could not load file or assembly 'Newtonsoft.Json'… | Plugin dependencies are missing or blocked by OS security. | Right-click the DLLs in …\\SpiraPlan\\DataSync → **Properties** → check **Unblock** (KB660). |
| Could not load file or assembly … manifest definition does not match the assembly reference (0x80131040) | Assembly mismatch following a Spira upgrade. | Replace all assemblies in …\\SpiraPlan\\DataSync with the DLL set matching the current Spira version. |
| An item with the same key has already been added | Multiple Spira properties mapped to the same Jira field ID. | Remove duplicate custom property mappings. |
| (429) Too many requests | Atlassian API rate limit exceeded. | Perform a time-boxed Reset Sync ("1 Hour Ago") and optimize release sync volume. |
| (410) Gone | Obsolete API endpoint called by an outdated plugin. | Update the DataSync plugin to the latest version. |
| HRESULT 0x80131904 / general HTTP errors | .NET-level connectivity/authentication faults. | Review base URLs, credentials, network routes, and refer to KB657. |

###  **Spira Authorization Errors**

* **You are not authorized to modify data mappings for the provided artifact type in the provided project.**  
  As of Spira 7.5, creating artifact mappings requires the sync user to have **Product Admin / Product Owner** permissions in the target product.

* **Unable to associate Spira artifact(s) in project \<PR\>, please check that the SpiraTest login has the appropriate permission.**  
  Typically caused by deleted Spira artifacts retaining active mappings to Jira issues, or attempts to recreate pre-existing associations.

* **Not Authorized to Create Releases  -  You need to be a Product Administrator to use this function!**  
  The sync account lacks rights to create versions in Spira. Assign the sync user a role with complete Product Administration rights.

* **The session was not authenticated, please call the Connection\_Authenticate() method first**  
  The Spira SOAP connection failed authentication. Verify the user credentials and SOAP service URL configured in datasyncservice.exe.config.

## Warning Codes

Warnings are logged for informational purposes and **do not halt execution**. Review warnings if specific fields fail to update as expected.

### WR-META03  -  Project Metadata Configuration Warning

* **Message:** [PR25] Jira project 'EVV' configuration issues detected that may cause sync failures: Jira Issue type 'Defect' (ID: 10020): Field 'priority' is not available in the project metadata.

* **Meaning:** A pre-sync validation scan introduced in plugin v8.5 identified that a field (such as Priority) is hidden or absent from the project metadata.

* **Action Required:** No action is required if fields sync successfully. Address only if issues consistently fail to populate that specific field.

### Mapping Warnings (WR72, WR83, WR84, WR85, WR143, ER75)

| Code | Message Summary | Meaning and Resolution |
| :---- | :---- | :---- |
| WR72 | Unable to locate incident mapping entry for issue priority \<name\> (ID=\<n\>) | A Jira priority has no equivalent Spira incident priority mapping. Map the priority values. |
| WR83 | Unable to locate requirement mapping entry for issue priority \<name\> | A Jira priority has no equivalent Spira requirement priority mapping. Map the priority values. |
| WR84 | Unable to locate requirement mapping entry for RQ Status ID#\<n\>. | A Spira requirement status has no equivalent Jira status mapping. |
| WR85 | Unable to locate requirement mapping entry for RQ Type ID#\<n\>. | A Spira requirement type has no equivalent Jira issue type mapping. |
| ER75 | Error processing requirement to Issue: Object reference not set... | Occurs when WR84/WR85 are unresolved during requirement sync. Map required types and statuses. |
| WR143 | Unable to automap some artifact properties, that will be ignored... | Auto-Map operates by exact name match. Values with distinct naming conventions (e.g., 1 - Critical vs Highest) must be mapped manually. |

### WR06  -  Jira Custom Field Not Found in Metadata

* **Message:** [PR\<n\>] JIRA custom field \<id\> was not found in custom field meta-data

* **Meaning:** The plugin cannot locate a Jira custom field matching the mapped Spira property, often caused by data type discrepancies.

* **Action Required:** Verify the custom field ID using the Jira Configuration Helper and ensure the Spira property type matches the Jira field schema.

### WR119  -  Unable to Find Matching Jira Transition for Status

* **Message:** WR119: Unable to find matching Jira transition for status '\<id\>'

* **Meaning:** A status update made in Spira cannot be executed in Jira because no valid transition exists from the issue's current status, or the sync account fails a workflow condition.

* **Action Required:** Adjust the Jira workflow to permit the transition from the current state, or remove workflow transition conditions restricting the sync service account.

### WRDUP\_PROJECT  -  Jira Project Mapped to Multiple Spira Projects

* **Message:** [JiraDataSync#11] WRDUP\_PROJECT: Jira project 'C360' is mapped to multiple Spira projects (PR:761, PR:762) in this data sync plugin.

* **Meaning:** Multiple Spira products share the same Jira External Key within a single plugin instance.

* **Action Required:** Eliminate shared project mappings. Reconfigure mappings to maintain a strict 1:1 relationship between Spira products and Jira projects.

### Description and Field-Update Warnings

* **Messages:**

  * This field was not updated by the Spira DataSync plugin. There may be a newer version of it in Spira.

  * Warning: This field was not updated by the Spira DataSync plugin. There may be a newer version of it in Jira.

* **Meaning:** The sync engine cannot determine which discrete field was modified and logs this message on artifact sync.

* **Action Required:** None. This indicates normal concurrency checks and does not signify data loss.

### User-Access Warnings

* **Message:** User '19' tried to access the data sync with ID '7'. They are not an admin of any products used by this data sync...

* **Meaning:** An account attempted to enumerate sync definitions without possessing administrative rights on the associated products. Often generated by the sync user itself during routine startup sweeps.

* **Action Required:** Informational; safe to ignore unless user administration access is compromised.

## User Synchronization

### How does user mapping work?

| Note: Make sure that this sync user in Spira is set up to the right timezone of the Jira. |
| :---- |

The sync maps Jira users to Spira users to properly assign fields such as **Owner**, **Detected By**, **Created By**, and comment authors:

* **Auto-Map Users = Yes:** Automatically matches accounts sharing identical usernames or email addresses. *Note:* Auto-Map will override manual user mappings.

* **Auto-Map Users = No:** Compares the email defined in the Spira user's **Jira ID** field against the email profile in Jira. Users are mapped individually.

To configure manual mappings: Go to **Administration → Users → View/Edit Users → [Select User] → Mapping Section → Jira DataSync → Jira ID** and enter the corresponding Jira account identifier.

### Can I bulk-update the Jira ID across many users?

**No.** There is currently no bulk-update mechanism for the Jira ID attribute in Spira. Values must be entered on individual user records.

### How do we handle Jira users who should not have access to Spira?

If external reporters submit tickets in Jira but should not access Spira, leaving them unmapped can result in artifacts falling back to the sync user or causing duplicate issues.

*Recommended Approach:* Create Spira user accounts for those external parties, but assign them to a **restricted security role with no login permissions**. This provides the necessary user mapping reference without granting application access.

### Why are users not mapping, and all artifacts assigned to the default user?

When **Auto-Map Users = No**, the plugin reads each Jira user's email address. If your Jira instance privacy settings **hide user emails**, the plugin cannot resolve identities, and attributes fall back to the default synchronization user.

*Resolution:* In Jira, configure email visibility to public within profile contact settings, or map each user manually using their unique Jira Account ID.

### 

### User-Mapping Warning Messages

| Warning Message | Meaning and Resolution |
| :---- | :---- |
| Unable to locate mapping entry for Jira user \<id\> so using synchronization user as detector. | The Jira user cannot be resolved (often due to hidden emails). Map the user manually or enable email visibility. |
| Unable to locate mapping entry for opener user id so not changing value | Unmapped author/opener identity; field remains unmodified. |
| unable to locate requested user | Informational warning: No Spira user shares the Jira username. Disable Auto-Map and map manually. |
| The reporter specified is not a user | An incident was detected by a Spira user lacking a corresponding Jira mapping. Populate that user's Jira ID. |
| WR75 / WR86: Unable to locate mapping entry... ignoring the assignee change | Jira assignee has no Spira mapping; assignee change is skipped. Map the user. |
| WR71 | Unmapped user encountered; attribute assigned to default sync user. |

### Why do synced comments show the DataSync service account as author?

**This is expected behavior.** Neither the Jira nor Spira REST APIs permit setting arbitrary authors on newly submitted comments. Comments will always post under the authenticated sync user account.

*Workaround:* Instruct users to @-mention their name or append signature text within comments so the original author is identifiable across platforms.

### Why don't comments sync both ways?

Bidirectional comment synchronization requires **identical time zones across both servers**. If system times deviate, new comments may be interpreted as past events and skipped. Align server clocks or configure the **Time Offset** setting on the plugin configuration page in Spira.

### What is the recommended sync user configuration?

Use a dedicated service account (e.g., JiraDataSync\_User) rather than a personal account. This ensures an unambiguous audit trail distinguishing automated sync modifications from human edits. The account must maintain an active status and retain **Product Owner** permissions across all integrated products (KB754).

## What Synchronizes (and What Doesn't)

### Can Spira Sprints map to Jira Sprints?** **(error** ER122 … (400) … Number value expected as the Sprint id **)

**No.** Jira Sprints and Spira Sprints are structurally distinct entities and cannot be mapped to one another.

### Can Test Cases sync to Jira?

**No.** Jira lacks standard work item equivalents for Test Cases. To view Spira test execution data directly within Jira, install the separate **SpiraTest Add-on for Jira**.

### How do Tasks sync?

Jira Tasks cannot map directly to Spira Tasks.

Jira issue types listed in Task Types map directly to Spira Tasks. Tasks created in Spira sync to Jira, and Jira updates sync back.   
New Tasks created in Jira are imported into Spira only on the Jira Cloud plugin in Complete sync mode.  
The Jira Server plugin never creates Spira Tasks from Jira. 

* Map Jira Tasks to Spira **Requirements (Type: User Story)** or to Spira **Incidents** (KB520).

* Tasks created under a Spira Requirement will push to Jira, and sub-task reverse sync works when items are created. If a Jira issue maps to a Spira Task and its parent maps to a Requirement, a linked Task is created under that Requirement in the RQ module. Keep two limitations in mind: the parent Requirement must already be mapped, and parent updates in Jira after creation are not synced due to technical limitations. 

* Verify the **Task Types** field is populated on the plugin configuration page.

### How does Release / version sync work?

Release synchronization is hardcoded in datasync and is bidirectional. Versions only synchronize when **actively assigned to an integrated work item**:

* **Incidents:** Detected Release maps to Affects Version; Resolved Release maps to Fix Version.

* **Requirements:** Release maps to Fix Version.

When importing from Jira, the engine prioritizes Fix Version over Affects Version. The **Planned** release field does not sync. Using createReleasesOnly restricts the integration to version creation without updating existing releases.

### A new integration syncs Releases but skips older Requirements/Incidents

The sync service only retrieves items **created or modified since the last recorded sync cycle**. Historical artifacts predating the integration are ignored by default.

*To import historical artifacts:*

> 1. Perform a **Reset Sync** back to a date preceding the oldest required artifact.

> 2. Alternatively, perform a minor bulk edit in Jira to update the Last Modified timestamp, prompting the sync engine to ingest them.

### Epic/Story hierarchy is missing, or Epics arrive as User Stories

* Confirm you are viewing artifacts in the Spira requirements **Tree View**, as flat lists do not display hierarchy.

* Ensure the Jira project allows all required fields during creation transitions.

* *Correcting Mismapped Types:* Updating an issue type ID mapping will **not** retroactively retype existing Spira requirements. You must manually update the requirement type within Spira or delete the mapped requirements, reset the sync window, and re-import.

###  **How do I map pre-existing releases to avoid duplicates?**

Prior to enabling release sync, identify the Jira Version ID for each release. Open each corresponding Spira release (**Releases → Overview**), enter the Jira Version ID into the **Jira ID** field, and save.

## Multi-Product Mapping

### Can two Spira products sync to the same Jira project?

**No.** The integration model is strictly **1:1**. Mapping multiple Spira products to a single Jira project key causes primary key collisions, field overwrites, and recursive update loops.

*Resolution:* Ensure every integrated Spira product links to a distinct Jira project (e.g., map Project UAT exclusively to JIRA-UAT).

### How do I run multiple integrations concurrently?

Multiple products can be linked within a single plugin instance provided they reside on the same Jira base URL. Integrating Jira instances across **different base URLs** requires running **separate DataSync engines** per URL.

### Can I copy an existing product's mappings to a new product?

Yes. Use Spira's **Clone Product** function (using the primary clone option, preserving the template). The cloned product retains External Keys and field mappings; then set Active to Yes for the integration on the Data Synchronization page when ready.

## Rate Limits (HTTP 429)

### Why am I getting 429 / "Too many requests"?

Atlassian applies automated rate limits when API request volumes exceed project tier thresholds. Large initial synchronizations, extensive release catalogs, or full "All Time" sync resets can easily trigger these thresholds (KB923).

### How do I recover from a rate-limit backlog?

Allowing the temporary block to expire will not clear pending operations queued in Spira; re-enabling the sync immediately re-triggers the rate limit.

*Recovery Procedure:*

> 1. Navigate to **Administration → Integration → Data Synchronization**.

> 2. Click **Reset Sync** and select **"1 Hour Ago"** (do not select "All Time").

> 3. Normal incremental processing will resume, clearing the backlog safely while ingesting active updates.

## Status and Field Behavior

### Why does an item's status revert in Spira after change?

Common causes:

> 1. **Server time discrepancy:** If system clocks differ, the engine may evaluate the older status as the latest change and revert the update. Align time zones or use the **Time Offset** configuration. In bidirectional conflicts, **Jira changes always take precedence**.

> 2. **Invalid transition paths in Jira:** If an item is moved to a mapped status in Spira, but the Jira workflow does not contain a valid transition path from its current state to the new state, Jira rejects the update or falls back to an alternate status. The plugin then reads that fallback status and updates Spira. Ensure Jira workflows accommodate all status transitions defined in your mapping table.

> 3. **Missing permissions:** The sync account lacks **Bulk Edit** in Spira, or transition permissions within Spira or Jira.

### Incidents created in Spira as "In Progress" appear as "Open" in Jira

Jira only permits issues to be created in statuses allowed by the workflow's creation transition. If an issue is submitted with an advanced status, Jira defaults to the initial step (e.g., Open). In bidirectional mode, the sync pushes the initial status back to Spira. Adjust the Jira workflow to permit the desired creation state, or update the status after initial creation.

### The sync clears unmapped Jira fields (Components, Labels, Versions (not Sprint))

In plugin versions 8.0+, the engine evaluates fields by name and may pass empty values if corresponding Spira properties are not defined. If this behavior occurs, temporarily restrict the integration to **Default Mode** (Jira → Spira unidirectional) and contact Inflectra support.

### Why are duplicate incidents being created?

Duplicates typically arise when:

* The **Jira ID** fails to write back to the Spira incident during initial creation.

* A Spira validation error or required custom property blocks the write-back operation.

* Multiple DataSync plugin instances are executing concurrently against the same project.

Verify that the Jira ID is populated on affected records, inspect the Spira Event Log for validation failures, and ensure no secondary DataSync service instances are running.

### How are attachments handled?

Attachments synchronize **only once**, during the initial sync of the artifact. Subsequent additions to attachments do not re-trigger sync. Embedded inline images in Spira rich-text fields are uploaded as Jira file attachments, but inline image markup is stripped to prevent broken image references.

## Jira Server / Data Center Specifics

### Is Jira Server still supported?

Jira Server / Data Center remains supported under maintenance mode (security fixes only). Jira Server integrations require an **on-premise** DataSync engine, and the plugin file must be named **JiraServerDataSync** (distinct from JiraDataSync used for Cloud).

### Jira Server 9.0+ fails with "Issue Does Not Exist" (404)

Jira Server 9.0 removed the /createmeta REST endpoint. If logs show 404 errors resolving /rest/api/2/issue/createmeta, update the plugin (KB687):

> 1. Stop the DataSync Windows service.

> 2. Remove the legacy JiraDataSync.dll.

> 3. Copy the updated JiraServerDataSync.dll (and associated dependencies) into …\\SpiraPlan\\DataSync.

> 4. In Spira Data Synchronization settings, edit the plugin definition and rename it to JiraServerDataSync.

> 5. Restart the Windows service.

### Jira Server returns 403 "AUTHENTICATION\_DENIED"

Indicates Jira is rejecting credentials across the REST interface:

* **CAPTCHA Lockout:** Excessive failed login attempts trigger an administrative CAPTCHA challenge. Log into the Jira web interface directly using the sync user credentials to resolve the challenge.

* **Basic Auth Disabled:** In Jira, verify **Administration → System → Security → Allow basic authentication on API calls** is enabled.

* **Personal Access Tokens (PAT):** Generate a Personal Access Token in Jira and supply it in the plugin's password configuration field.

*Note on Duplicates:* If an authentication failure occurs after an issue is created in Jira but before the identifier is saved back to Spira, the next cycle will generate a duplicate issue. Resolve the authentication error first, then manually delete duplicate items. Soft-delete items rather than purging them, as soft-deleted items preserve external mapping IDs to prevent recreation.

## The SpiraTest Add-on for Jira

The SpiraTest Add-on is an independent Jira Cloud application that surfaces Spira test coverage matrices within Jira issues. It does **not** perform artifact data synchronization.

**Configuration:**

> 1. In Jira, navigate to **Settings (Gear Icon) → Apps → Manage Apps → SpiraTest Add-on for Jira → Configure**.

> 2. Supply the connection parameters:

   * **SpiraPlan URL:** The base application URL (e.g., <https://mycompany.spiraservice.net>, without trailing slashes or page names).

   * **Username:** A valid Spira user login.

   * **API Key / RSS Token:** Found in the Spira **User Profile** (must include the curly braces {...}).

> 3. **CORS Configuration:** In Spira, navigate to **System Administration → System → Security Settings → Allowed Domains** and add your Jira instance URL to permit cross-origin API calls.

> 4. *Prerequisite:* Requires Spira version **6.3.0.1** or higher.

## Cloud-Hosted DataSync Troubleshooting Checklist

When diagnosing issues on cloud-hosted DataSync instances (KB265):

> 1. Navigate to the Inflectra **Customer Area → My Cloud Subscriptions → Spira-DataSync → Configure**.

> 2. Enter the credentials for the Spira sync user and click **Test** to validate connectivity.

> 3. Verify that the **Active** option is checked, then click **Save**.

> 4. Inside Spira, go to **System Admin → Integrations → Data Synchronization** and click **Reset Sync**.

> 5. Allow a full sync polling interval to complete.

> 6. Open **Admin → Event Log** and review all log entries.

### How does retry logic operate following a failure?

The sync service processes artifacts modified since the timestamp of the last **successful** sync.

* If an entire sync cycle fails, the execution state is set to **Failed**, the sync timestamp is not advanced, and the engine attempts a full run on the next cycle.

* If a cycle completes successfully while specific items fail validation, those individual items are **not** retried automatically. Perform a **Reset Sync** to force re-evaluation of skipped items.

### Updating Expired Credentials

* When a **Spira Password** changes: Update the credentials in the Inflectra **Customer Area** → My Cloud Subscriptions → Data Sync, then click Test.

* When a **Jira API Token** changes: In Spira, navigate to Admin → Data Synchronization → [Plugin] → Edit → Jira API Key, paste the new token, save, and perform a Reset Sync.

