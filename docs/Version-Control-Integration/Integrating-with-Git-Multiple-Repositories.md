# Integrating with Git (Multiple Repositories)

## Introduction
!!! abstract "Compatible with SpiraTeam and SpiraPlan"

The standard [Git plug-in](Integrating-with-Git.md) connects each Spira product to one Git repository. If the code for a product is split across several repositories, use the **Git multi-repository plug-in** (GitMultiRepoProvider) instead. It lets one Spira product browse several Git repositories at once, as long as:

- all the repositories are on the same Git server, under a common base URL (for example `https://github.com/my-organization`)
- the same login and password (or Personal Access Token) can read all of them

Like the standard Git plug-in, it clones a read-only "bare" copy of each repository onto the Spira server and fetches updates from there. **The plug-in does not make any changes to your repositories.**

The two plug-ins are installed and configured separately, so you can use the standard Git plug-in for some products and the multi-repository plug-in for others.

## Installing the Plug-In
Cloud hosted users can skip this section: the plug-in is included as part of the normal installation process, in the same place as the standard Git plug-in. On-premise users can also skip it if their Spira installation already has **GitMultiRepoProvider.dll** in its "VersionControl" sub-folder.

Otherwise, copy **GitMultiRepoProvider.dll** from the plug-in zip archive into the "VersionControl" sub-folder of the Spira installation.

The plug-in also needs **LibGit2Sharp.dll** and the **lib\win32** folder. Spira 6+ already includes these in the "VersionControl" folder for the standard Git plug-in. If they are not there, copy them from the plug-in zip archive into the "VersionControl" folder too, keeping the `lib\win32\x64` and `lib\win32\x86` sub-folders as they are in the archive.

## Configuring the Plug-In in Spira
First, set up the plug-in at the system level:

- Log in as a system admin, and go to System Administration > Integration > Source Code
- If there is not already an entry for "GitMultiRepoProvider", click "Add" to go to the Plug-in details page

Complete the form on this page as below:

- **Name**: The name must be "GitMultiRepoProvider". Spira uses this name to find the plug-in file (GitMultiRepoProvider.dll), so it must match exactly
- **Description**: The description is for your use only, and does not affect operation of the plug-in
- **Active**: If checked, the plug-in is active and able to be used for any product
- **Connection Info**: The base URL that all the repositories share, without any repository name (for example `https://github.com/my-organization`). The plug-in builds the clone URL of each repository by adding "/" and the repository name to this URL
- **Login / Password**: The user id and password (this should be a Personal Access Token (PAT) for many providers) used to read every repository in the list. If you are accessing public repositories anonymously, enter "*anonymous*" for both the username and password fields
- **Custom 01**: By default, Spira stores the copies of the repositories in the `C:\ProgramData\Inflectra\Spira\GitProvider` folder. If you would like to use a different location, enter the full folder path here (for example `C:\Git\Repositories`)
- **Custom 02**: A comma-separated list of the names of the repositories to browse (for example `web-app, mobile-app, team/shared-library`)
- **Custom 03 -- Custom 05**: Optional. Each Custom field holds up to 255 characters, so if your list of repositories is longer than that, continue it in Custom 03, then Custom 04, then Custom 05

When you enter the list of repositories:

- The plug-in reads Custom 02, Custom 03, Custom 04 and Custom 05 in that order, and skips any that are blank
- Each repository name must fit inside one field: do not split a name across two fields
- Spaces around each name are ignored, and so are empty entries
- If a name appears more than once (ignoring upper and lower case), the plug-in uses it once
- A name can include a sub-path, for example `team/shared-library` for a repository inside a group or sub-group

![](img/Integrating_with_Git_16.png)

When finished, click "Insert". You will be taken back to the Source Code list page, with GitMultiRepoProvider listed as an available plug-in.

!!! info "Test Connection"
    The connection test succeeds only when every repository in the list can be reached with the login and password provided. If the test fails, check the spelling of each repository name, and check that the login can read all the repositories.

!!! info "GitHub and GitLab"
    When connecting to repositories on GitHub or GitLab, use a Personal Access Token instead of your password in the password field. Your password may work for public repositories, but you will always need a Personal Access Token for private repositories. Make sure the token has access to every repository in the list.

    Learn more about setting up these tokens for [GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) and [GitLab](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html).

## Use the Plug-In for Your Product
Once the plug-in has been configured at the system level, you can use it for any product:

- Go to the product you want to connect to the repositories as a product admin
- Go to Product Admin > General Settings > Source Code
- Find the GitMultiRepoProvider row, make sure the product dropdown has your current product selected, and click the arrow to the right of the product name
- You will now be on the "GitMultiRepoProvider Product Settings" page for your chosen product
- If not already active, set "Active" to yes and click "Save"
- Override any of the system-wide settings this product needs. In particular, set **Connection Info** to the base URL and **Custom 02** (and, if needed, Custom 03 to Custom 05) to the list of repositories for this product
- Click "Save" after making any changes

![](img/Integrating_with_Git_17.png)

!!! info "Blank product settings use the system values"
    When a field on the product settings page is blank, Spira uses the value entered for that field at the system level. For example, if Custom 03 lists repositories at the system level, a product with a blank Custom 03 also browses those repositories. To give a product its own list, enter it in the same Custom fields that are filled in at the system level.

## How Multiple Repositories Appear in Spira
Click on the "Source Code" or "Commits" menu items under the Developing tab to browse the repositories.

- **Files and folders**: each repository appears as a top-level folder named after the repository (for example `web-app`). The repository's own folders and files are inside it. Two repositories can contain the same file path (for example `README.md`); each one appears under its own repository folder
- **Branches**: each branch is shown with its repository name in front of it, for example `web-app/origin/main` or `mobile-app/origin/develop`. When you choose one of these branches, Spira shows only that repository
- **@default branch**: the branch list also includes a branch called **@default**, which is selected by default. It shows the default branch of every repository at the same time, each under its own repository folder
- **Commits**: when @default is selected, the commit list shows the commits from all the repositories. When a repository branch is selected, it shows only that repository's commits. Commits are shown with their short hash, as with the standard Git plug-in

Linking commits to Spira artifacts works the same way as with the standard Git plug-in. You can read more about working with source code in Spira at the links below:

- [Source code files](../Spira-User-Manual/Source-Code.md/#source-code-file-list)
- [Commits](../Spira-User-Manual/Commits.md/#commit-list)
- [Linking to artifacts in commit messages](../Spira-User-Manual/Commits.md/#linking-to-artifacts-in-commit-messages)
- [Troubleshooting source code integration](../Spira-User-Manual/Source-Code.md/#troubleshooting-source-code-integration)

## Adding and Removing Repositories
To add or remove a repository, edit the list in Custom 02 to Custom 05 and click "Save". The plug-in clones a new repository the first time Spira needs it.

When you remove a repository from the list, it no longer appears in Spira, but its copy stays on the Spira server. If you add it back later, the plug-in reuses that copy.

## Data Purging
The plug-in stores a bare copy of each repository on the Spira server, in the same folder as the standard Git plug-in: `C:\ProgramData\Inflectra\Spira\GitProvider` (or the folder entered in Custom 01, followed by `\GitProvider`). Each copy is in its own folder, named after the repository's full clone URL with every character other than letters and numbers replaced by an underscore.

Copies are not deleted automatically, even when you remove a repository from the list or deactivate the plug-in for a product. To permanently remove a repository from the Spira server, find its folder in this location and delete it.
