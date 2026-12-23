# Release Notes for Inflectra.ai

## December 24 2026
!!! bug "Bug fixes and enhancements"
    - Fix Inflectra.ai quick actions sometimes responding in a different language from the artifact [IN:13937] [IN:13974]
    - Let Inflectra.ai use the current date and time [IN:13835]

## December 11 2026

!!! bug "Bug fixes and enhancements"
    - Correct Inflectra.ai answers about loading SpiraApps and SpiraApp Developer Mode [IN:14010] [IN:14011]
    - Improve Inflectra.ai answers to test automation questions [IN:14007]
    - Stop Inflectra.ai from declining some valid questions about Spira as off-topic [IN:14014]

## November 27 2026

!!! success "New features"
    - **[Creating and updating your Spira data](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#creating-and-updating-your-spira-data)**

        You can now ask the agent to create and update your data in Spira. It proposes the actions it wants to take and makes no change until you approve them.

        - As an Inflectra.ai subscriber, I can ask agents to modify my data and approve/reject the operations before they execute [RQ:5719]

!!! bug "Bug fixes and enhancements"
    - Allow the Inflectra.ai sidebar to be resized horizontally and viewed full screen [IN:13563]
    - Fix incorrect test case links in the results of the requirement test coverage evaluation [IN:12792]
    - Keep the "AI action in progress in another tab" indicator visible for as long as the other tab is producing a response [IN:13649]
    - Move the [quick actions](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#quick-actions) below the chat box, restyle them as chips, and let you show or hide them [IN:13655]

## October 14 2026

!!! success "New features"
    - **[Ask questions about your data in Spira](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#asking-about-your-spira-data)**

        The chat interface can now answer questions about your own data in Spira. Ask about your requirements, incidents, tests, and more, and get an answer grounded in live data.

        - As an Inflectra.ai user, I can ask questions about my Spira data and get answers grounded in live data retrieved from Spira, so I can explore my data without leaving the page [RQ:5776]
        - As an Inflectra.ai user, I can ask about how to use Spira and about my own data in the same conversation, and get accurate answers with documentation sources for the how-to questions [RQ:5720]

!!! bug "Bug fixes and enhancements"
    - Explain [what happens when Inflectra.ai is not enabled for a product](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#when-inflectraai-is-not-enabled-for-a-product): the action buttons now stay visible but disabled, with a tooltip explaining that Inflectra.ai is not enabled for the product [IN:13608]
    - Fix existing test steps, risk mitigations, and requirement scenarios not being included in the information sent to Inflectra.ai when generating related content [IN:13156]
    - Keep the documentation used by Inflectra.ai up to date automatically when the Spira documentation changes, so answers reflect the latest content [IN:13310]
    

## September 24 2026

!!! bug "Bug fixes and enhancements"
    - As an Inflectra.ai chat user in Spira, I see the response typed out progressively and the sidebar clearly shows when it's busy, so the conversation feels natural and I always know when I can interact again [RQ:5775]
    - Keep the Inflectra.ai sidebar open as you navigate between pages in Spira, so you no longer need to reopen it each time [IN:13353]
    - Return the cursor to the chat box after each response, so you can type your next message straight away [IN:13478]

## September 08 2026

!!! success "New features"
    - **[Helper AI Agent](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#chat-interface)**

        A redesigned Inflectra.ai sidebar introduces a chat interface with a built-in Helper AI Agent that answers questions about how to use Spira by searching through the product documentation. You can ask it questions about Spira's features and get a direct, documented answer without leaving the page you are working on. The Helper AI Agent remembers your conversation so you can ask follow-up questions naturally, and the chat interface supports multiple named threads so you can keep separate topics organized and return to them later.

        - As an Inflectra.ai subscriber, I can launch the Helper AI Agent directly from the Inflectra.ai sidebar in Spira [RQ:5647]
        - As an Inflectra.ai subscriber, I can use the Helper AI Agent to ask a question about how to use Spira and get an answer without leaving the application [RQ:5659] [RQ:5714] [RQ:5711]
        - The Docs Helper agent responds accurately, cites documentation sources, and politely declines off-topic questions [RQ:5712] [RQ:5713]

!!! bug "Bug fixes and enhancements"
    - Fix a prompt execution failure when generating a requirement from a test case in the Inflectra.ai sidebar [IN:13275]

## July 06 2026

!!! bug "Bug fixes and enhancements"
    - Fix a bug preventing the Release Analysis feature from working correctly [IN:13072]
    - Fix a bug related to the position of AI-generated test steps [IN:13090]
    - Add support for improved model choices, specifically for multi-modal interactions (for use by Inflectra.ai in Rapise) [IN:12803]
    
## June 12 2026

!!! bug "Bug fixes and enhancements"
    - Fix a bug related to data scrolling in the sidebar [IN:12278]
    - Fix a bug related to EARS analysis follow-up actions [IN:12860]
    - Modifies the tooltip styling in the sidebar [IN:11390]
    - Removes unnecessary AI parameters in some regions [IN:12849]

## May 29 2026

!!! bug "Bug fixes and enhancements"
    - Fix artifact names being created without spaces when using French language settings [IN:12554]
    - Fix bugs related to using the Requirement Coverage feature in other languages than English [IN:12739] [IN:12740] [IN:12771] [IN:12772]
    - Fix Release Analysis not working under certain conditions [IN:12774]

## May 18 2026

!!! success "New features"
    - **[Requirement Test Coverage](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-test-coverage)**

        - As an Inflectra.ai and Requirement user, from a Requirement details page, I can evaluate the Test Coverage of the Requirement using Inflectra.ai [RQ:5626]

## April 20 2026

!!! bug "Bug fixes and enhancements"
    - Upgrade all Inflectra.ai calls that use Claude 3.7 Sonnet to use Amazon Nova Pro or Claude Sonnet 4.5 [IN:12451]

## April 3 2026

!!! bug "Bug fixes and enhancements"
    - Fix a bug when generating stories in non-English languages [IN:12280]
    - Fix a bug for scenarios creation under certain circumstances [IN:11789]
    - Improve the quality of the analysis for releases in early stages of development [IN:11870]

## January 30 2026

!!! bug "Bug fixes and enhancements"
    - Resolved an issue where the Inflectra.ai icon was missing from the MyPage for some trial customers [IN:12138]
    - Clicking a link within Inflectra.ai no longer interrupts work execution [IN:12062]
    - Enhanced general accessibility features for Inflectra.ai [IN:12092] [IN:12049]

## December 24 2025

!!! success "New features"
    - **Sidebar design and user experience**

        - As an Inflectra.ai user, when I start an AI action, the actions and groups disappear, so I can focus on the chat with the AI [RQ:5418]
        - As an Inflectra.ai user, when I finish an AI action, I always see a follow-up that lets me do another action straight away [RQ:5419]

    - **[Automated product generation](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#my-page)**

        - As a system admin, I can choose which artifacts to create when making a new product using Inflectra.ai [RQ:5584]
        - As a system admin, I can choose to add child requirements when I create a new product from the My Page using Inflectra.ai [RQ:5562]
        - As a system admin, I can choose to add test cases when I create a new product from the My Page using Inflectra.ai [RQ:5563]
        - As a system admin, I can choose to add risks when I create a new product from the My Page using Inflectra.ai [RQ:5565]
        - As a system admin, I can choose to add tasks requirements when I create a new product from the My Page using Inflectra.ai [RQ:5564]

!!! bug "Bug fixes and enhancements"
    - Improve Inflectra.ai artifact generation (especially test cases and test steps) to be less likely to fail due to JSON parsing problems [IN:11863]
    - Mention the character limit in the prompt for entering the product name during AI product creation [IN:11957]
    - Improve how the Inflectra.ai sidebar is only shown on product-specific pages when AI is enabled for that product [IN:11961]
    - Fix the Inflectra.ai sidebar refusing to do release analysis if the release's requirements have parents not associated with the release [IN:11966]

## December 12 2025
!!! success "New Features"
    - **[Automated product generation](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#my-page)**

        - As a system admin, I can create a new product with requirements from the My Page using Inflectra.ai [RQ:5561]
        - As a system admin, I can create a new product with a name and description from the My Page using Inflectra.ai [RQ:5560]
        - As a system admin, I can open the Inflectra.ai sidebar from the My Page [RQ:5558]

!!! bug "Bug fixes and enhancements"
    - Fix the requirement EARS Analysis being grayed out when you perform a follow up action and the follow up action not being grayed out after a page refresh [IN:11669]
    - Include an error message for Release Analysis if no requirements are in the release instead of letting AI guess [IN:11768]
    - Fix requirement BDD Scenarios generating with Cucumber keywords in English instead of the language of the requirement content [IN:11838]

## November 14 2025
!!! bug "Bug fixes and enhancements"
    - Add elapsed days to the data included for release analysis prompt, to reduce risk of AI math errors [IN:11791]
    - Improve formatting of release analysis output to make it more similar to the EARS analysis feature [IN:11799]
    - Improve language detection by improving how languages are named and how AI works out what language to use [IN:11769]
    - Update Inflectra.ai to fall back to using the user's Spira culture setting (if supported) instead of English in cases where the automated language detection can not pick a supported language [IN:11798]

## November 4 2025
!!! bug "Bug fixes and enhancements"
    - Fix inflectra.ai requests failing when the artifact description is empty [IN:11803]

## October 31 2025
!!! success "New Features"
    - **[Release analysis](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#release-analysis)**
        - As an Inflectra.ai and release user, I can analyze the broader status of my release, to gain a better understanding of its content and progress [RQ:5450]

!!! bug "Bug fixes and enhancements"
    - **[Language support](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#supported-languages)**
        - Enhance Inflectra.ai to provide results in the same language as the input (for example French) [IN:11698]


## October 17 2025
!!! success "New Features"
    - **[Release analysis](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#release-analysis)**
        - As an Inflecta.ai and release user, I can open the Inflectra.ai side panel on the release details page [RQ:5429]
        - As an Inflectra.ai and release user, I can summarize the requirements in a release, to gain a better understanding of its content and progress [RQ:5428]
        - As an Inflectra.ai and release user, I can log the analysis of my release's requirements, to gain a better understanding of its content and progress [RQ:5451]

## October 3 2025
!!! bug "Bug fixes and enhancements"
    - Make previous chat interactions appear grayed out compared to the current one [RQ:5412]
    - Remove 'Create Task' follow-up button for EARS Analysis when it cannot be used [IN:11581]
        {: .edition-spiratest }

## September 19 2025
!!! bug "Bug fixes and enhancements"
    - Prepare Inflectra.ai for upcoming integration with Rapise 8.6
    - Show hand icon when hovering cursor over button group titles, so users know they can interact with the title [IN:11561]

## September 5 2025
!!! success "New Features"
    - Sidebar design and user experience
        - As an Inflectra.ai user, when I open the sidebar, actions I can take are grouped together clearly, so I can easily see and understand what I can do [RQ:5404] 
        - As an Inflectra.ai user, when I open the sidebar, I can collapse action groups so I can focus on the actions I need [RQ:5405] 
        - As an Inflectra.ai user, when I open the sidebar, I can expand a collapsed action group so I can focus on the actions I need [RQ:5408] 
        - As an Inflectra.ai user, when I open the sidebar, it remembers for my machine and browser the state of action group (whether they are expanded or collapsed) [RQ:5409] 
        - As an Inflectra.ai user, I can invoke any action inside a sidebar group, so I can use the functionality I need [RQ:5410] 

## August 22 2025
!!! success "New Features"
    - **[Requirement analysis against EARS](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#ears-analysis)**
        - As a requirement user, when I use Inflectra.ai to analyze a requirement, I can save the analysis as an attachment to the requirement [RQ:5400]
        - As a requirement user, when I use Inflectra.ai to analyze a requirement, I can create a task against the requirement of how to improve the requirement [RQ:5401]
            {: .edition-spiraplan .edition-spirateam}
    
!!! bug "Bug fixes and enhancements"
    - Fix Inflectra.ai action buttons text not being lined wrapped with long phrases or on small screens [IN:11430]
    - Fix the tag ai-augmented being added multiple times to a requirement if you click to Improve its description more than once in a row [IN:11457]
    - Stop text wrapping on list page grids when Inflectra.ai is enabled [IN:11468]
    - Update Inflectra.ai deterministic messages to handle single and plural phrases consistently [IN:11051]

## August 7 2025
!!! success "New Features"
    - **[Requirement analysis against EARS](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#ears-analysis)**
        - As a requirement user, after I have analyzed a requirement using Inflectra.ai, I can ask Inflectra.ai to improve how the requirement is written [RQ:5360]
        - As a requirement user, when I use Inflectra.ai to improve how the requirement is written, screenshots are preserved [RQ:5361]
        - As a requirement user, when I click the "Improve?" button, I can improve the requirement for EARS using Inflectra.ai [RQ:5362]
    
!!! bug "Bug fixes and enhancements"
    - Ensure localizations fall back to English for individual strings not currently translated [IN:11403]
    - Improve how Inflectra.ai updates in Spira after a new release by improving its cache expiration mechanisms [IN:11398] and [IN:11402]
    - Improve the consistency of creating artifacts using Inflectra.ai by using an agentic flow to ensure data is correctly formatted more reliably [IN:11252]
    

## July 25 2025
!!! success "New Features"
    - **[Requirement analysis against EARS](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#ears-analysis)**
        - As a requirement user, I see a button to analyze the current requirement against "EARS" on the Inflectra.ai sidebar of the details page [RQ:5353]
        - As a requirement user, when I use Inflectra.ai to analyze a requirement, I can analyze it using EARS, to give me a score out of 5 about the requirement [RQ:5355]
        - As a requirement user, when I use Inflectra.ai to analyze a requirement, I can analyze it using EARS, to give me guidance about how I can improve the requirement [RQ:5359]
    

!!! bug "Bug fixes and enhancements"
    - Improve the sidebar close button to look more consistent with other close buttons in Spira [IN:11312]


## July 11 2025
!!! success "New Features"
    - As an Inflectra.ai and requirement user, from the [requirement hierarchy list page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirements-list-pages) I can create child requirements for a requirement using Inflectra.ai [RQ:5357]
    - Improve the performance of Inflectra.ai in Australia by upgrading it to be able to use Amazon Nova models [IN:11290]

!!! bug "Bug fixes and enhancements"
    - Improve how the inflectra.ai sidebar chat provides feedback to the end user with a progress bar for artifacts being created in Spira [IN:10960]
    - Update Inflectra.ai to better handle single and plural phrases AND Match the case of the Button [IN:11051]
    

## June 27 2025
!!! success "New Features"
    - **[Requirement list page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirements-list-pages)**

        - As an Inflectra.ai and requirement user, I can see the Inflectra.ai button on the requirement list pages [RQ:5317]
        - As an Inflectra.ai and requirement user, I can open the Inflectra.ai side panel on the requirement list pages [RQ:5318]
        - As an Inflectra.ai and requirement user, from the requirement list page I can select 1 to 10 requirements to perform Inflectra.ai actions on [RQ:5319]
        - As an Inflectra.ai and requirement user, from the requirement list page I can create test cases for 1 to 10 requirements using Inflectra.ai [RQ:5320]
        - As an Inflectra.ai and requirement user, from the requirement list page I can create tasks for 1 to 10 requirements using Inflectra.ai [RQ:5321]
            {: .edition-spiraplan .edition-spirateam}
        - As an Inflectra.ai and requirement user, from the requirement list page I can create scenarios for 1 to 10 requirements using Inflectra.ai [RQ:5341]
        - As an Inflectra.ai and requirement user, from the requirement list page I can create risks for 1 to 10 requirements using Inflectra.ai [RQ:5322]
            {: .edition-spiraplan .edition-spirateam}

!!! bug "Bug fixes and enhancements"
    - Fix Inflectra.ai Sidebar sometimes not appearing due to race condition between loading scripts and setting the necessary data on the page [IN:11172]
    - When Inflectra.ai is used to generate a test case with test steps for a requirement, include the number of test steps created for each test case in the list of test case links [IN:11016]

## June 13 2025
!!! bug "Bug fixes and enhancements"
    - Improve the reliability of Inflectra.ai producing consistent outputs for artifacts created from requirements, test cases, and risks [IN:11125]

## May 30 2025
!!! bug "Bug fixes and enhancements"
    - Add syntax highlighting to BDD scenarios created for a [requirement](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page) [IN:10978]
    - Fix Inflectra.ai showing chat history from multiple demos in the same region when accessed from the same browser [IN:11041]
    - Improve the performance of Inflectra.ai in Singapore by upgrading the model used to Amazon Nova [IN:11101]
    - Improve the quality of generated BDD scenarios, including to ensure they always exclude the requirement name [IN:11079]

## May 16 2025
!!! success "New Features"
    - As a [requirement user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page), when I use Inflectra.ai to create content the requirement hierarchy is given as extra context [RQ:5266]
    - As a [requirement user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page), when I use Inflectra.ai to create content the component is given as artifact data [RQ:5272]
    - As a [requirement user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page), when I use Inflectra.ai to create content the product name is given as extra context [RQ:5275]
    - As a [requirement user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page), when I use Inflectra.ai to create content the requirement type is given as part of the artifact info [RQ:5265]
    - As a [requirement user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page), when I use Inflectra.ai, the quality of the content is more useful and of higher quality, to save me time improving the outputs manually [RQ:5267]
    - As a [risk user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#risks-details-page), when I use Inflectra.ai to create content the product name is given as extra context [RQ:5276]
        {: .edition-spiraplan .edition-spirateam}
    - As a [risk user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#risks-details-page), when I use Inflectra.ai to create content the risk type, probability and impact is given as artifact data [RQ:5271]
        {: .edition-spiraplan .edition-spirateam}
    - As a [risk user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#risks-details-page), when I use Inflectra.ai, the quality of the content is more useful and of higher quality, to save me time improving the outputs manually [RQ:5269]
        {: .edition-spiraplan .edition-spirateam}
    - As a [test case user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#test-case-details-page), when I use Inflectra.ai to create content the components are given as artifact data [RQ:5273]
    - As a [test case user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#test-case-details-page), when I use Inflectra.ai to create content the product name is given as extra context [RQ:5274]
    - As a [test case user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#test-case-details-page), when I use Inflectra.ai to create content the test case type is given as artifact data [RQ:5270]
    - As a [test case user](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#test-case-details-page), when I use Inflectra.ai, the quality of the content is more useful and of higher quality, to save me time improving the outputs manually [RQ:5268]

!!! bug "Bug fixes and enhancements"
    - Fix Inflectra.ai showing options on the [requirement details page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page) for creating tasks and risks, when using SpiraTest [IN:11040]
        {: .edition-spiratest }
    - Hide Inflectra.ai buttons when the user does not have permissions to perform the particular API actions associated with the button [IN:10976]
    - Include the currently displayed risk mitigations in the information to AI when generating new mitigations [IN:10999]
        {: .edition-spiraplan .edition-spirateam}
    - Include the currently displayed test steps in the information to AI when generating content based on a test case [IN:10997]
    - Provide users with a clearer error message when a response can not be provided as it contravenes our responsible AI policy, to help users better understand what is going on [IN:11009]
    - Reduce the chance of Inflectra.ai not giving responses, by decreasing false positives from requests it thinks contravene Inflectra's responsible AI policies [IN:10996]

## April 2025
!!! success "New Features"  
    - **[Requirement details page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#requirement-details-page)**:

        - As an Inflectra.ai user, I can see the Inflectra.ai icon on requirement details page, so I can access the AI features for a requirement [RQ:5196]
        - As an Inflectra.ai user, I can open the Inflectra.ai side panel on the requirement details page, so I can access the AI features for a requirement [RQ:5200]
        - As an Inflectra.ai and requirement user, I can use the Inflectra.ai side panel to generate test cases from a requirement [RQ:5202]
        - As an Inflectra.ai and requirement user, I can use the Inflectra.ai side panel to generate BDD scenarios for a requirement [RQ:5218]
        - As an Inflectra.ai and requirement user, I can use the Inflectra.ai side panel to generate risks for a requirement [RQ:5217]
            {: .edition-spiraplan .edition-spirateam}
        - As an Inflectra.ai and requirement user, I can use the Inflectra.ai side panel to generate tasks from a requirement [RQ:5216]
            {: .edition-spiraplan .edition-spirateam}
    
    - **[Test case details page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#test-case-details-page)**
    
        - As an Inflectra.ai user, I can see the Inflectra.ai icon on test case details page, so I can access the AI features for a test case [RQ:5197]
        - As an Inflectra.ai and test case user, I can use the Inflectra.ai side panel to generate requirements from a test case [RQ:5220]
        - As an Inflectra.ai and test case user, I can use the Inflectra.ai side panel to generate test steps for a test case [RQ:5219]
    
    - **[Task details page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#task-details-page)**
        {: .edition-spiraplan .edition-spirateam}
    
        - As an Inflectra.ai user, I can see the Inflectra.ai icon on task details page, so I can access the AI features for a task [RQ:5198]
        - As an Inflectra.ai and task user, I can use the Inflectra.ai side panel to generate sample code with tests for a task in a variety of languages [RQ:5222]
        - As an Inflectra.ai and task user, I can use the Inflectra.ai side panel to generate sample code for a task in a variety of languages [RQ:5221]

    - **[Risk details page](../Spira-User-Manual/Inflectra-Ai-In-Spira.md/#risks-details-page)**
        {: .edition-spiraplan .edition-spirateam}

        - As an Inflectra.ai user, I can see the Inflectra.ai icon on risk details page, so I can access the AI features for a risk [RQ:5199]
        - As an Inflectra.ai and risk user, I can use the Inflectra.ai side panel to generate risk mitigations for a risk [RQ:5223]
    
    - As an Inflectra.ai user, when I access the Inflectra.ai sidebar all text is localized for me, so I can interact with the sidebar in my preferred supported language [RQ:5232]