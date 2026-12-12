---
title: Data protection
description: Document processing activities and technical and organizational measures under the GDPR and export a data protection protocol
icon: :bootstrap-data-protection:
lang: en
---

# :bootstrap-data-protection: Data protection

The **General Data Protection Regulation (GDPR)** sets out detailed requirements for companies and organizations to collect, store and manage personal data.
It applies to European organizations that process personal data of individuals in the EU, as well as organizations outside the EU that target individuals living in the EU.
For more information, visit the [official website](https://europa.eu/youreurope/business/dealing-with-customers/data-protection/data-protection-gdpr/index_en.htm) of the EU.

The **Data protection** add-on documents in i-doit up what the GDPR asks for:

- the **processing activities**: which personal data an organization processes, why, on which legal basis, who has access, and which external processors are involved;
- the **technical and organizational measures (TOMs)**: which threats exist, which measures counter them, and how far they are implemented and reviewed.

From this documentation, the add-on creates a **data protection protocol** as PDF for each organization or information security domain.

This page describes the classes and the page of the add-on.
A complete example is in the [Data protection use case](usecases/data-protection.md).

## Open the add-on

When the add-on is installed, see [Add-on management](../admin/addons.md), you find it in two places:

- **Inventory > Data protection** opens the page of the add-on, see [The Data protection page](#the-data-protection-page).
- In the [Finder](finder/finder.md), the [collection](basics/collections.md) **Data protection** contains all classes of the add-on.
    The icon next to the heading **Data protection** on the add-on page opens the Finder in a new tab.

The add-on has no own rights.
What you see and change follows your [rights and permissions](../admin/rights-and-permissions.md) for the classes and categories of the CMDB.
To create an organization or an information security domain on the add-on page, you need the permission to create objects of that class; otherwise the notification _Limited permissions_ appears.

The texts of the add-on page are in English, also in the German interface.
General elements such as class names, the **New entry** button, and the buttons of dialogs follow the interface language.

## Organizations and information security domains

The add-on documents data protection per **controller**.
A controller is either:

- an **Organization**, usually a company or a group of companies, or
- an **Information security domain**, a part of an organization with its own requirements, for example the departments _Administration_ and _Production_.

You assign information security domains to an organization in its category **Information security domains**.
Both classes carry the categories in which the processing activities and the measures are recorded.

## Classes and categories

The collection **Data protection** contains these classes:

| Class | Purpose | Categories of the add-on |
|---|---|---|
| **Organization** | Controller (class of i-doit up, extended by the add-on). | Processing activities, Risk management, Measure implementation status, Measure implementation review, Information security domains |
| **Information security domain** | Controller within an organization. | Processing activities, Risk management, Measure implementation status, Measure implementation review; also _Location (linked objects)_ |
| **Process** | A processing activity, for example a newsletter. | Processing purpose and management, Processed data, External processors; also _Contacts_ |
| **Data category** | A kind of personal data, for example e-mail addresses. | Category of data |
| **Data transfer** | A transfer of data to a third country or an international organization. | Data transfer |
| **External data processor** | A service provider that processes data on behalf of the controller. | Data processing agreement; also _Address and contact_, _Employees (linked objects)_, _Contacts (linked objects)_ |
| **Measure (TOM)** | A technical or organizational measure. | Security measure |
| **Threat** | A threat, for example fire. | none |

The categories and their attributes:

| Category | Attributes |
|---|---|
| **Processing activities** (multi-value) | **Processing activity** (object of the class Process, required). |
| **Information security domains** (multi-value) | **Information security domain**. |
| **Processing purpose and management** | **Purposes of the processing**, **Deletion strategy**, **Protection requirement confidentiality**, **Protection requirement availability**, **Protection requirement integrity** (each Normal, High, or Very high). |
| **Processed data** (multi-value) | **Title**, **Data categories** (objects of the class Data category), **Affected persons**, **Who can access the data?**, **Legal basis** (the cases of Art. 6 GDPR), **Legal basis description**, **Is the data collected directly from the data subject?**, **Data origin (if not collected from the data subject)**, **Transfer to third countries or international organisations** (objects of the class Data transfer). |
| **External processors** (multi-value) | **Data processor** (an organization or an external data processor). |
| **Category of data** | **Special category under Article 9 of the EU GDPR** (yes/no), **Data protection classification** (Low or no protection needed, High protection requirement, Very high protection requirements), **Personal data relating to criminal convictions and offences or related security measures** (yes/no). |
| **Data transfer** | **Purpose of the transmission**, **Data transfer to a third country** (yes/no), **Recipient of the data**, **Guarantees referred to in the second subparagraph of Article 49(1)**. |
| **Data processing agreement** | **Concluded data processing agreement** (yes/no), **Link to DPA**. |
| **Security measure** | **Category** (values you define), **Implementation details**, **Reasons**. |
| **Risk management** (multi-value) | **Threat**, **Security objectives** (Availability, Confidentiality, Integrity, Intervenability, Transparency, Unlinkability), **Risk assessment** (Normal, High, Very high), **Measures for adequate protection (Article 32 EU GDPR)**, **Detailed risk analysis**. |
| **Measure implementation status** (multi-value) | **Measure** (required), **Implementation date**, **Implementation status** (In planning, Not implemented, Partially implemented, Implemented), **Implementation by**. |
| **Measure implementation review** (multi-value) | **Measure**, **Review date**, **Reviewed by**, **Result of last review** (Correctly implemented, Not correctly implemented, Needs attention), **Details**. |

## The Data protection page

**Inventory > Data protection** opens the page of the add-on.

When you open the page for the first time, the dialog **Quick tour** introduces the add-on; **Done** closes it.

On the left, **Controllers** lists the organizations and information security domains, each with its class below the name.
**Add** opens a menu with **Organization** and **Information security domain**.
The dialog **Create Organization** or **Create Information security domain** asks for the **Name**; **Save** creates the object.
Without any controller, the page shows _No organization objects documented_ with the same **Add** button.

![The Data protection page with the organization "DOC-TEST Organization" selected. On the left, the list "Controllers" with the button "Add" shows an information security domain and the organization. On the right are the buttons "Export PDF" and "Preview", the section "Processing activities" with the button "Add process" and one process, and the section "Implemented measures (TOMs)" with the button "New entry" and the message "No measures implemented".](../img/user/gdpr-page.png)

Select a controller to see its data protection documentation:

- The heading shows the name and the class; the icon next to it opens the object.
    Below it, **Data protection details** explains that you add the processes and measures for the data protection protocol here.
- **Export PDF** downloads the data protection protocol, **Preview** shows it in i-doit up, see [Data protection protocol](#data-protection-protocol).
- **Processing activities** lists the processes assigned to the controller with the columns **Actions**, **Name**, **Purposes of the processing**, **Data categories**, **Affected persons**, **Who can access data?**, **External data processors**, and **Has concluded DPA?**.
    **Add process** creates an entry in the category **Processing activities**.
    The dialog **Add process** lists the objects of the class **Process**; select one with the radio button in front of its row and click **Save**.
    **New object** in the dialog creates a new process, which you then select.
    If there are no processes, the table shows _No processing activities assigned_.
- **Implemented measures (TOMs)** lists the measures with the columns **Actions**, **Measure**, **Implementation status**, **Threats**, **Risk assessment**, **Review date**, and **Result of last review**.
    **New entry** creates an entry in the category **Measure implementation status**.
    The dialog asks for the **Measure** (required), the **Implementation date**, the **Implementation status**, and **Implementation by**.
    If there are no measures, the table shows _No measures implemented_.

![The dialog "New entry" on the Data protection page. It has the field "Measure", marked as required, and the fields "Implementation date", "Implementation status", and "Implementation by". At the bottom are the buttons "Save" and "Cancel".](../img/user/gdpr-new-entry.png)

The icon **Show info** in the column **Actions** opens the panel **Details of _name_** on the right.
It shows the categories of the process or the measure and lets you add or edit their entries directly:

- for a process: **General** (name and description), **Processed data**, **Processing purpose and management**, and **External processors** with the columns **Title**, **Address**, **Has concluded DPA?**, and **Link to DPA**;
- for a measure: the general data, **Security measure**, **Risk management**, **Measure implementation status**, and **Measure implementation review**.

Each section has an icon that opens the category in the object, and **Edit** or **Add** to change the entries in place.

![The panel "Details of DOC-TEST Newsletter" on the right of the Data protection page. It shows the sections "General" with name and description, "Processed data" with the message "No processed data defined", and "Processing purpose and management" with the purposes of the processing, the deletion strategy, and the protection requirements. Each section has an icon to open the category and a button "Edit" or "Add".](../img/user/gdpr-process-details.png)

## Data protection protocol

**Export PDF** downloads the protocol of the selected controller as `Data_protection_protocol_for_<name>.pdf`; spaces in the name become underscores.
**Preview** shows the same PDF on the page **Export data protection protocol** in i-doit up.
There, **Export PDF** downloads it, and **Back** returns to the add-on page.

The protocol contains:

1. A title page _Data protection protocol for <name>_ with the name of the user who created it and the date.
2. A table of contents.
3. **Processing activities**: one chapter per process with the purposes of processing, the deletion strategy, the data controller and data processors under the GDPR, the processed data categories and affected persons, the transfers, and the legal bases for processing.
4. **Technical and organizational measures**: one chapter per measure.

The protocol only contains the sections that have data; for example, an empty **Deletion strategy** does not appear.

## Quick guide

The two areas of the page correspond to the two parts of the GDPR documentation.

### Processing activities

Document all processing activities of the controller.
Create an object of the class **Process**, for example with **Add process** and **New object** on the add-on page, and fill in the categories **Processed data**, **Processing purpose and management** and, if external parties are involved, **External processors**.
The section answers these questions:

- Why do we need this process?
- What data is included?
- Whose data do we use?
- Who can access this data?
- Has a data processing agreement been signed?

### Implemented measures (TOMs)

Document the measures that protect the data.
Create objects of the class **Threat** and of the class **Measure (TOM)**, and fill in the category **Security measure** of the measure.
Then open the **Organization** or the **Information security domain**: assign the threat in the category **Risk management** and the measure in the category **Measure implementation status**.
When the implementation has been reviewed, record the result in the category **Measure implementation review**.
The section answers these questions:

- Which threats do we have?
- Which measures do we want to implement?
- How high is the risk?

[Detailed use case](usecases/data-protection.md){ .md-button .md-button--primary }

## Further readings

- [Data protection use case](usecases/data-protection.md), a complete example with a newsletter and a building insurance.
- [Collections](basics/collections.md) and [Classes](basics/classes.md).
- [Rights and permissions](../admin/rights-and-permissions.md).
