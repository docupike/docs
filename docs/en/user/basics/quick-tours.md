# Quick tours

i-doit up explains its main areas with **Quick tours**.
A Quick tour is a dialog with a few pages, each with an animation or a picture and a short text.
It opens automatically the first time you open an area that has one.
All tours can be read again at any time in the **Explore guide**.

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of `4.0.0-rc.5` (`js/src/modules/Onboarding`: `data.tsx`, `OnboardingModal.tsx`, `TutorialPage.tsx`, `FirstTime.tsx`, `OnboardingDrawer.tsx`, `onboarding.saga.js`; user settings `onboarding.global` and `onboarding.page` in `SettingsBundle/config/default/definitions.yaml`) and the documentation instance (4.0.0-rc.4, 10.12.2026). The earlier version described three tours with pop-overs on single controls and a replay that navigates to the page; neither exists in the code. -->

## How a tour behaves

When you open an area with a tour that you have not seen yet, the dialog **Quick tour** opens over the page.

![The dialog "Quick tour" on the Report Manager page: a picture of the report editor, the heading "Create a report", the questions "Which IT assets were purchased last quarter? How many laptops are in repair?" and a text about filtering objects and choosing the columns. At the bottom "Step 1 / 2", the button Next and the link "Skip tour".](../../img/user/basics/quick-tours-modal.png)

The dialog shows one page of the tour at a time:

- **Step x / y** shows where you are (only for tours with more than one page).
- **Next** and **Back** move between the pages.
- **Done** on the last page closes the tour.
- **Skip tour** closes the tour before the last page.
- **Esc** also closes the tour.

However you close it, the tour counts as seen and does not open again for your user account.
This is saved per user and per tour, so every user sees each tour once, independent of the browser.

### Your very first tour

The first tour you ever see starts with a welcome page (*Congratulations!*) with the buttons **Start tour** and **Skip tour**.
After the tour, or if you skip it, a final page *One last thing* points to the documentation and to the Explore guide; close it with **Confirm**.
The welcome page is shown only once per user.

<!-- REVIEW (`cpm358`, 2026-12-10): The final page says "Just click on the person icon in the upper right corner and press explore guide". In 4.0 the Explore guide is in the help menu (question mark icon), not in the user menu behind the avatar (`OnboardingMenu.js`, `UserMenu.js`). Reported to development; the text here describes the actual place. -->

## The tours

| Tour | Opens on | Pages |
|---|---|---|
| **Finder** | [Finder](../finder/finder.md) | *Group assets in collections*, *Document assets: Classes and Categories*, *Populate i-doit up: Import, API and new objects*, *Edit existing object* |
| **Object details** | [Object details page](object-details.md) of any object (except the license category) | *Details of your assets*, *Favorites*, *Widgets and Tools* |
| **License** | Category **License batches** of a license object | *Adjust license dates*, *Log license history* |
| **Reports** | [Report Manager](../reporting/report-manager.md) and report pages | *Create a report*, *Run a report* |
| **Settings** | Any page in **Settings** | *Customize i-doit up's data structure*, *Manage Users, Roles and User Groups*, *Assign Rights and Permissions* |
| **Documents Creator** | Pages of the add-on Documents Creator | *Create user-friendly documents*, *Design your documents*, *Send documents to audience* |
| **Data Protection** | Pages of the add-on Data Protection | *GDPR compliant data privacy management* |

The tours **Documents Creator** and **Data Protection** open only if the add-on is available in your installation.
The Locations view, the Networks page and the worlds have no tour.

## Read a tour again: Explore guide

1. Click the question mark icon in the [top bar](top-bar.md#help).
2. Choose **Explore guide**.
    A panel opens on the right.
3. Select a page in the list on the left.
    The list is grouped by tour and contains every page of every tour.
4. Close the panel with **Close** or the **×** at the top.

![The panel "Explore guide" over the Finder: on the left the list of all tours, grouped under Finder, Object details, License, Reports, Settings and Documents Creator, with "Group assets in collections" selected; on the right the picture and the text of this page and the button Close.](../../img/user/basics/quick-tours-explore-guide.png)

The Explore guide only shows the content.
It does not move you to the page the tour belongs to, and it does not reset whether a tour counts as seen.

## Switch tours off

There is no setting to switch tours off for a tenant or for all users.
Each user closes each tour once.

<!-- REVIEW (`cpm358`, 2026-12-10): Whether a user or an administrator can reset the "seen" state so that tours open again is not provided in the user interface; the state is stored in the user settings `onboarding.global` and `onboarding.page`. Martin to decide whether this is worth mentioning (for example for trainings). -->

## Further readings

- [Top bar](top-bar.md#help), the help menu with the Explore guide
- [Object details page](object-details.md)
- [Finder overview](../finder/finder.md)
- [Report Manager](../reporting/report-manager.md)
