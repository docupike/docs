---
title: Documents Creator
description: Create PDF documents from your CMDB data, reuse them as templates, and send them by e-mail on a schedule
lang: en
render_macros: false
---

# Documents Creator

<!-- REVIEW (`cpm358`, 2026-12-10): written from the code of addon-documents v2.0.1-rc.1 (manifest `public/addon.json`, `frontend/src/pages/*`, `frontend/src/locales/en.json`, `src/`) and the i-doit up core 4.0.0-rc.5 (`AutomationBundle`). Images follow when the add-on is installed on the documentation instance. -->

The Documents Creator turns the data of your CMDB into PDF documents, for example an inventory report for an audit, an overview of your services for management, or a data sheet per server.
A document is a template: it defines chapters and sections and which objects and attributes they show.
Each time you generate the PDF, the Documents Creator fills the template with the current data.
Mailings send the PDF by e-mail, once or on a schedule.

This page describes the pages of the add-on, how you build a document, the template syntax of Markdown sections, the mailings, and the rights.
The AI functions are described in [Documents Creator with AI](documents-creator-ai.md).

## Open the Documents Creator

Choose **Reporting > Documents Creator** in the main menu.
The entry is there when the Documents Creator add-on is installed, see [Add-on management](../admin/addons.md), and you hold at least one of its [rights](#rights).

The add-on has three pages:

| Page | Content |
|---|---|
| **List** | The global documents and the documents of the current tenant. |
| **Details** | The settings and the mailings of one document. |
| **Edit** | The editor with chapters, sections, layout, header and footer, and mailings. |

The PDF itself opens in a preview dialog, see [Generate a PDF](#generate-a-pdf).

## Global and tenant documents

The list has two entries on the left:

- **Global documents** are available in all tenants.
- **Documents of _tenant_** are available only in the tenant you are working in.

A global document is one template that every tenant can use.
The data in the PDF always comes from the tenant in which you generate it.
A tenant document is not visible in other tenants.

## The list of documents

The list shows the documents of the selected entry in a table:

| Column | Content |
|---|---|
| **Actions** | **Open** opens the [details page](#the-details-page), **Edit** opens the [editor](#edit-a-document). The menu **More** offers **Generate PDF**, **Duplicate**, and **Delete**. |
| **Document title** | The title of the document. |
| **Created by** | The user who created the document. Without the right to view users, the cell shows that you have no permission. |
| **Created on** | Date and time of creation. |
| **Active mailings** | The mailings of the document. Shown only with the right _Manage mailings_. |
| **AI** | Whether the document was written by the AI, see [How AI-generated content is marked](documents-creator-ai.md#how-ai-generated-content-is-marked). Shown only if AI is available. |

Above the table are the buttons **Add** and **Delete**.
**Delete** removes all selected documents after a confirmation.

### Add a document

1. Select **Global documents** or the documents of your tenant.
2. Click **Add**.
    If AI is available, the dialog **Create document** first asks for **Blank template** or **Create with AI**; for the AI, see [Create a document with AI](documents-creator-ai.md#create-a-document-with-ai).
3. In the dialog **Add new document** (for global documents: **Add new global document**), enter a **Document title**.
4. Optionally enter a **Description** with up to 300 characters.
5. Confirm.

The new document opens in the editor.
It starts with two chapters:

- **Title page** with a headline that carries the document title, an empty second headline, and a Markdown section that prints the creator and the creation date.
- **Table of contents**.

### Duplicate a document

1. In the list, open **More** in the row of the document and choose **Duplicate**.
2. In the dialog **Duplicate document**, check the **Document title** (preset: the title with the suffix _(Copy)_) and the **Description**.
3. Under **Duplicate to tenant**, choose **Global documents (Available for all tenants)** or a tenant.
4. Confirm.

This way you turn a tenant document into a global document or copy a document into another tenant.

### Delete a document

Choose **More > Delete** in the row of the document, or select several documents and click **Delete** above the table.
Confirm with **Yes, delete**.
The images stored with the document are deleted too.

## The details page

**Open** in the list leads to the details page of a document.
Its header shows the title, below it _Global document_ or _Tenant document_, and the buttons **Edit**, **Delete**, and **Generate PDF**.

On the left, **Overview** has two entries:

- **Document** shows the **Document settings**: **Document title**, **Description**, and, if the AI wrote content, the field **AI** with the badge.
- **Mailings** shows the mailings of the document, see [Mailings](#mailings).

The back arrow returns to the list.

## Generate a PDF

**Generate PDF** is in the list (**More**), on the details page, and in the editor.

1. Click **Generate PDF**.
    The dialog **Generate PDF document** shows the progress.
    Depending on the document size, this may take a while; **Cancel** stops the generation.
2. The preview **Preview PDF "_title_"** shows the finished PDF.
3. Click **Download** to save the file, or **Close**.

In the editor, **Generate PDF** uses the current state of the editor, including changes you have not saved yet.

If a section cannot be rendered, the notification _Document can't be generated_ appears.
In the editor, the chapters concerned carry a warning icon, and the sections show _Please check section for error_.

## Edit a document

**Edit** opens the editor.
The header shows **Edit document _title_**, the buttons **Save** and **Generate PDF**, and the back arrow.

The left column has two parts:

- **Document settings** with **Title and description**, **Format and layout**, **Header and footer**, and **Mailings**.
- **Chapters** with the chapters of the document and the button **Add**.

Select a chapter to edit its sections in the middle.
The right column then shows the settings of the selected chapter or section.

Changes to chapters and sections take effect only with **Save**.
If you leave the editor with unsaved changes, i-doit up asks for confirmation (_You will lose all unsaved work._).
Changes under **Title and description** are saved directly (_Document saved_).

### Format and layout

**Format and layout** defines the page format for the whole document:

| Field | Values |
|---|---|
| **Orientation** | **Portrait** or **Landscape**. |
| **Format** | A4 (default), the ISO formats A0 to A6, B0 to B6, C0 to C6, 4A0 and 2A0, or **Custom format** with **Width** and **Height**. |
| **Margins** | **Top**, **Left**, **Right**, **Bottom** in millimeters; default 20 each. |

A chapter uses this format unless you choose **Edit layout** in its settings and switch from **Use default format and layout** to **Use defined format and layout for chapter**.

### Header and footer

Under **Header and footer**, switch on **Add header to document** or **Add footer to document**.
For each area you set:

- **Height**.
- **Text** with Markdown; **Text editor** opens an editor with toolbar and preview, **Check supported markdown** shows the supported syntax.
- **Image**, uploaded by drag and drop or **Choose file**, with alignment and size.
- **Pagination**: **Add pagination to header** or **footer** and its **Position**.

Each chapter can leave out the header or footer with **Exclude header from chapter** and **Exclude footer from chapter**.

### Chapters

The list under **Chapters** shows all chapters in PDF order.

- **Add > Add manually** opens **Add new chapter**; enter a **Chapter title**.
    **Add > Generate with AI** is described in [Generate a chapter with AI](documents-creator-ai.md#generate-a-chapter-with-ai).
- Drag a chapter to move it, or use **Change order** with **Send to top**, **Move up**, **Move down**, and **Send to bottom**.
- The trash icon deletes a chapter after a confirmation.
    The **Table of contents** cannot be deleted (_Cannot delete default chapter_); switch it off instead.
- The pencil icon next to the chapter title renames the chapter.
- A crossed-out eye marks a chapter that is not included in the PDF.

The **Table of contents** has its own settings: **Add table of contents to document** switches it on or off, **Title** sets its heading, **Exclude from table of contents** leaves out its own entry, and **Exclude header from table of contents** and **Exclude footer from table of contents** leave out header and footer.

### Sections

A chapter consists of sections.
Click **Add** at the end of a chapter and choose the section type:

| Section | Content |
|---|---|
| **Markdown** | Text in Markdown with the [template syntax](#markdown-sections-and-templates), for example tables filled from the CMDB. |
| **Headline** | A heading with the size H1, H2, or H3 and an alignment. |
| **Object details** | A data sheet per object: one row per attribute. |
| **Custom table** | A table with one row per object and one column per attribute. |

Each section has an icon to change its position and a trash icon (_Delete section?_).

### Object details and custom tables

Both sections show objects of your CMDB.
You define two things:

1. **Data source**: Click **Edit data source**.
    The dialog explains: _The objects in your database serve as a data source._
    Click **Add condition** to filter, for example by class or by an attribute value; several conditions are combined with AND or OR.
    **Find objects** and the **Objects preview** show which objects match.
2. **Attributes**: Click **Add attributes** and select the attributes to show.
    New sections start with the title and the class of the object.

For a custom table, the Documents Creator recommends at most six attributes, so that the table stays readable in the PDF.

Documents created with earlier versions can also contain the section **Text**.
It works like a Markdown section with placeholders (**Add data**: **Link data source**, **Author**, **Date and time**, **Date**) and can still be edited, but no longer added.

## Markdown sections and templates

A Markdown section contains Markdown and the template language Twig.
When the PDF is generated, the Documents Creator evaluates the template and reads the data from the CMDB.

- **Markdown editor** opens an editor with a toolbar (bold, italic, headings, lists, table, code block, and more).
    **Object query** inserts a query block; **✎ edit query** opens the dialog **Edit object query**, in which you choose **Columns** (attributes) and **Filters** instead of writing the query.
- **Syntax help** opens the reference **Markdown template syntax help** with examples.

The template language offers:

| Element | Meaning |
|---|---|
| `{{ title }}`, `{{ creator }}`, `{{ creation_date }}`, `{{ creation_datetime }}` | Document title, the name of the user who created the document, creation date, creation date and time. |
| `object.find` | Query builder for objects: `.filter()` narrows the objects, `.with(category, [fields])` selects the attributes of a category, `.execute()` runs the query. |
| `f.eq`, `f.neq`, `f.like`, `f.lt`, `f.gt`, `f.in`, `f.range`, `f.and`, `f.or`, `f.not`, … | Filter criteria for `.filter()`. |
| `findClasses()`, `findClassesByName()` | Read the classes of the CMDB. |
| `{% if %}`, `{% for %}`, `{% set %}`, filters such as `upper`, `date`, `default` | Twig basics: conditions, loops, variables, formatting. |

Example from the syntax help, a table of servers with their CPU cores:

```twig
{% set servers = object.find
    .filter(f.eq('cmdb.general.classification', 'server-class-id'))
    .with('cmdb.general', ['title', 'description', 'purpose'])
    .with('cmdb.cpu', ['cores', 'vendor', 'model'])
    .execute() %}

| Name | Description | CPU Cores |
|------|-------------|-----------|
{% for server in servers %}
{% set entry = server.data['cmdb.general'][0].data %}
{% set cpuEntry = server.data['cmdb.cpu'][0].data %}
| {{ entry.title }} | {{ entry.description }} | {{ cpuEntry.cores }} |
{% endfor %}
```

Each object returns its data per category under `data`; a category entry is a list, so single-value categories are read with `[0]`.

## Mailings

A mailing sends the PDF of a document by e-mail to fixed recipients, once or repeatedly.
You manage the mailings of a document on its details page under **Mailings** or in the editor under **Document settings > Mailings**.

The page **Mailings** _in current tenant_ lists the mailings of the document in the tenant you are working in.
A global document can therefore have its own mailings in every tenant.

| Column | Content |
|---|---|
| **Actions** | The info icon opens the details of the mailing; the pause or play icon pauses or starts it. |
| **Name** | The mailing title. |
| **Status** | **Active**, **Paused**, or **Done** (no further execution: the end date has passed or a one-time execution has run). |
| **Last execution**, **Next execution** | Date and time. |
| **Repeating option** | The schedule in words, for example _Repeat every week on Monday._ |
| **Recipients** | The e-mail addresses. |

### Add a mailing

1. Open **Mailings** and click **Add**.
    The dialog **Add new mailing** opens.
2. Enter the e-mail settings:
    - **Mailing title** (required).
    - **Recipients** (required): type an e-mail address and select it; repeat for further recipients.
    - **Subject** (required). The PDF is attached under this name.
    - **Message** (required, up to 10,000 characters). It is preset with a short standard text.
3. Click **Next**.
4. Set the schedule:
    - **Date of execution**: date and time of the first execution (required).
    - **Repeat execution**: switch off for a one-time mailing.
    - **End date of execution**: optional; without it the mailing repeats until you pause or delete it.
    - **Repeat mailing every:** a number and **Day**, **Week**, **Month**, or **Year**.
        With **Week**, select at least one weekday under **Repeat every week on:**.
        With **Month**, choose under **Repeat every month on:** a day of the month or a weekday, for example _the 1st Monday of month_ or _the last Friday of month_.
5. Click **Save**.

New mailings are active immediately.

### Show, change, pause, and delete mailings

The info icon in the row opens the details of a mailing with three entries:

- **E-mail settings**: title, recipients, subject, and message; **Edit** opens **Edit e-mail settings**.
- **Schedule**: status, **Date of execution**, **End date of execution**, **Next execution**, and the repetition; **Edit schedule** changes it, the pause or play button pauses or starts the mailing.
- **Logs**: one row per execution with **Execution** (time), **Status** (**Finished**, **Pending**, **Failed**), **Recipients**, and **System annotation**, for example the addresses to which the e-mail could not be sent.

To pause or start a mailing, click the pause or play icon and confirm.
To delete mailings, select them and click **Delete**.

### How a mailing runs

At the time of execution, i-doit up generates the PDF of the document in the tenant of the mailing and sends one e-mail per recipient with the PDF attached.
The PDF is generated with the rights of the user who created the mailing, so it contains the data this user may see.
Addresses that are not valid e-mail addresses are skipped and noted in the log.
The execution counts as failed if the e-mail could not be sent to any recipient.

The mailings are stored as automations of i-doit up and are carried out by i-doit up, see the right **Automation** in [Rights and permissions](../admin/rights-and-permissions.md).

## Rights

Grant the rights under **Settings > User management > Rights**, topic **Add-on rights > Documents Creator**, see [Rights and permissions](../admin/rights-and-permissions.md).

| Right | Allows |
|---|---|
| **Download documents** | Open the list and the details pages, generate the PDF, preview and download it. |
| **Manage documents** | Additionally add, edit, duplicate, and delete documents. |
| **Manage mailings** | See the mailings of documents and the column **Active mailings**; add, change, pause, start, and delete mailings. |
| **Use AI features** | Use the AI functions, see [Documents Creator with AI](documents-creator-ai.md). The right adds to the others; to create or change documents with AI, a user also needs **Manage documents**. |

A user without any of these rights sees _Limited right_ instead of the list.
If you click an action that your rights do not cover, a notification _Limited right_ appears.

## Limits

- The description of a document takes up to 300 characters, the message of a mailing up to 10,000 characters.
- A mailing needs at least one valid e-mail address.
- A mailing runs with the rights of the user who created it; if that user loses rights, the PDF of the mailing changes accordingly.
- The PDF of a global document contains the data of the tenant in which it is generated; for mailings, the tenant of the mailing.
- Large documents take longer to generate.

## Further readings

- [Documents Creator with AI](documents-creator-ai.md), create documents, generate chapters, and improve texts with AI.
- [Rights and permissions](../admin/rights-and-permissions.md), grant the rights of the Documents Creator.
- [Add-on management](../admin/addons.md), install and enable add-ons.
- [Report Manager](reporting/report-manager.md), tabular reports without PDF layout.
