---
title: Documents Creator with AI
description: Create documents, generate chapters, and improve texts with AI in the Documents Creator
lang: en
---

# Documents Creator with AI

<!-- REVIEW (`cpm358`, 2026-12-10): written from the code of addon-documents v2.0.1-rc.1 (`frontend/src/pages/Documents/*`, `frontend/src/api/useAiAction.ts`, `src/agent/*`, `frontend/src/locales/en.json`). The images were taken with an earlier version of the add-on; new images follow when the add-on is installed on the documentation instance. -->

The [Documents Creator](documents-creator.md) can use an AI model to draft a whole document from a short description, to add a chapter to an existing document, and to improve a text you already wrote.
The generated chapters are regular chapters with Markdown sections, so you edit, reorder, and export them like any other content.
Everything the AI wrote stays marked as such, in the document overview, in the editor, and in the PDF.

This page describes the three AI functions, how AI-generated content is marked, what you need to use the functions, and how usage limits work.
Everything else about documents, chapters, and sections is described in [Documents Creator](documents-creator.md).

## What the AI functions do

- **Create a document with AI** builds the structure and the chapters of a new document from your description.
- **Generate a chapter with AI** adds one chapter with content to an existing document.
- **Improve with AI** rewrites the text of a Markdown section according to your instruction, for example more concise or more formal.

The AI reads the classes and categories of your CMDB to write Markdown sections that query your objects, so the generated tables and lists are filled from your data when the PDF is generated.
The AI never changes CMDB data.

## Requirements

- **AI is available.**
    The Documents Creator is connected to an AI model.
    If it is not, the AI functions are hidden: **Add** creates a blank document directly, the **AI** column is missing from the list, and the entries **Generate with AI** and **Improve** are not shown.
- **You hold the right _Use AI features_** of the Documents Creator.
    Without it, the AI functions are visible, but clicking them shows the notification _Limited right_.
- To create or change documents, you also need the right **Manage documents**, see [Rights](documents-creator.md#rights).

### Grant the right

1. Open the user menu (avatar at the top right) and choose **Settings**.
2. Go to **User management > Rights**.
3. Under _Add-on rights_, choose **Documents Creator** and click **New right**.
4. Select the user, role, or group, select the right **Use AI features**, and save.

![The rights page in i-doit up with "Documents Creator" selected under Add-on rights. The "New right" form shows the fields "User / Role / Group" and "Right". The Right dropdown lists the four rights of the Documents Creator: "Download documents", "Manage documents", "Manage mailings", and "Use AI features".](../img/user/documents-creator/ai-right.png)

## Create a document with AI

1. Open **Reporting > Documents Creator** and choose **Global documents** or the documents of a tenant.
2. Click **Add**.
    The dialog **Create document** offers **Blank template** and **Create with AI**.

    ![The "Create document" dialog in i-doit up Documents Creator with two cards, "Blank template" and "Create with AI". The card "Create with AI" is selected. At the bottom are the buttons "Next" and "Close".](../img/user/documents-creator/ai-create-document.png)

3. Select **Create with AI** and click **Next**.
4. Enter a **Document title**.
5. Describe the document under **What do you want to create?**.
    The field takes up to 3,000 characters.
    Name the purpose, the scope, the structure, requirements such as standards, and the tone.
    Alternatively click one of the suggestions below the field, for example _Disaster recovery plan_ or _IT onboarding guide_, which fills in a complete description that you can adapt.

    ![The dialog "Create document with AI" in i-doit up Documents Creator with the field "Document title", the text area "What do you want to create?" showing placeholder guidance, and suggestion chips such as "Disaster recovery plan", "Incident response report", and "IT onboarding guide". At the bottom are the buttons "Back", "Generate", and "Close".](../img/user/documents-creator/ai-prompt.png)

6. Click **Generate**.

The AI first plans the structure and then writes the chapters one by one.
The dialog shows the progress.
When the generation is finished, the new document opens in the editor.
The description you entered is stored as the document description.

Each generated chapter contains a headline and a Markdown section.
Where it makes sense, the Markdown contains a query that reads objects from your CMDB, for example a table of all services with their purpose and status.
Review the chapters, change the texts, and remove what you do not need, as you would with a manually created document.

## Generate a chapter with AI

1. Open a document in the editor.
2. Next to **Chapters**, click **Add** and choose **Generate with AI**.

    ![The chapter list in the editor of i-doit up Documents Creator. The "Add" menu next to "Chapters" is open and offers "Add manually" and "Generate with AI". The existing chapters carry the badge "AI generated".](../img/user/documents-creator/ai-chapter-menu.png)

3. Describe what the chapter should cover.

    ![The dialog "Generate chapter with AI" in i-doit up Documents Creator with a text area and the hint "Describe what the chapter should cover. AI will generate the content automatically." At the bottom are the buttons "Generate" and "Cancel".](../img/user/documents-creator/ai-chapter-dialog.png)

4. Click **Generate**, or **Cancel** to close the dialog.

The chapter is appended to the end of the chapter list.
Move it with **Change order** like any other chapter.

## Improve a text with AI

1. Open a chapter in the editor.
2. In a **Markdown** section, click **Improve**.
    The dialog **Improve with AI** shows the current text under **Original**.

    ![The dialog "Improve with AI" in i-doit up Documents Creator. The left column "Original" shows the current Markdown text, below it chips such as "Make it more concise", "Improve grammar and spelling", and "Make it more formal", a text field for an instruction, and the button "Generate". The right column "Result" is still empty. At the bottom are the buttons "Save" and "Close".](../img/user/documents-creator/ai-improve.png)

3. Click one of the chips, for example **Make it more concise** or **Simplify the language**, or write your own instruction with up to 1,000 characters.
4. Click **Generate**.
    The rewritten text appears under **Result**, with the changes highlighted against the original.
5. Decide about the result:
    - **Apply** takes the result over as the new working text, so that you can refine it with a further instruction; the label _Unsaved changes_ appears.
    - **Apply and Save** takes the result over into the section and closes the dialog.
    - **Discard** drops the result.
6. **Save** takes the working text over into the section; **Close** leaves the section unchanged.

Save the document in the editor afterwards.

**Improve** rewrites the text only.
Queries and placeholders in the Markdown stay as they are.
The function is available for Markdown and text sections, not for object details or custom tables.

## How AI-generated content is marked

The Documents Creator records for every chapter and every section whether the AI wrote it:

- **AI generated** marks content the AI wrote and nobody changed since.
- **AI assisted** marks content the AI wrote and a user edited afterwards.

The badges appear in the **AI** column of the document list, next to the chapters in the editor, and under each section.
Hover over a badge for the reasoning: the EU AI Act requires that AI-generated content is marked as such.

![The editor of i-doit up Documents Creator with the chapter "Executive Summary" opened. The chapter and its sections carry the badge "AI generated". The Markdown section shows a text and a query that lists services with their purpose, description, and status, with the buttons "Markdown editor" and "Improve" above it.](../img/user/documents-creator/ai-chapter-badges.png)

A document counts as _AI generated_ when all its content came from the AI, and as _AI assisted_ when AI content and user content are mixed.
The generated PDF carries a corresponding note.
Content you write yourself carries no badge.

## Markdown sections with CMDB queries

Chapters that the AI writes use the **Markdown** section.
Besides Markdown, this section understands a template syntax with which you read objects from the CMDB when the document is generated:

- Variables such as the document title, the creator, and the creation date.
- The object query builder `object.find`, which selects objects by class or category and reads the fields you need.
- Filter helpers such as `f.eq` or `f.and` to narrow the result.

Click **Syntax help** in a Markdown section for the complete reference with examples, and **Markdown editor** to edit the section with a toolbar and a preview, where **✎ edit query** opens a visual editor for the query.
See [Markdown sections and templates](documents-creator.md#markdown-sections-and-templates).

## Usage limits

The AI functions can be limited by requests and tokens per day and per week.
If limits are set, the list of documents shows your current usage under **AI usage** at the top right.

When a limit is reached, the dialog **AI usage limit reached** appears instead of the AI function.
Daily limits reset at midnight, weekly limits on Monday.

## Further readings

- [Documents Creator](documents-creator.md), chapters, sections, mailings, and the rights of the add-on.
- [Rights and permissions](../admin/rights-and-permissions.md), where the right _Use AI features_ is granted.
- [Add-ons](../admin/addons.md), the Documents Creator is an add-on of your i-doit up instance.
- [Model Context Protocol (MCP)](../admin/mcp.md), connect an AI client that reads and writes your CMDB.
