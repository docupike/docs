---
title: Data protection use case
description: Create Data protection use case / General Data Protection Regulation use case
icon: :bootstrap-data-protection:
lang: en
---

# :bootstrap-data-protection: Data protection use case

<!-- REVIEW (`cpm358`, 2026-12-10): checked against the code of addon-gdpr v1.2.0-rc.0 (manifest `public/addon.json`, `frontend/src/pages/*`): menu, collection, classes, categories, attributes, and buttons. Images follow when the add-on is installed on the documentation instance. -->

This use case walks through the [Data protection](../gdpr.md) add-on with two examples: a newsletter as a processing activity and a building insurance as a measure.

The **Data protection** add-on can be found in the main menu at **Inventory > Data protection**.
The classes of the add-on can be found in the [Finder](../finder/finder.md) in the collection **Data protection**, which contains all the classes required for GDPR-compliant documentation.

The **Data protection** add-on provides two important areas, the **Processing activities** (processing of personal data) and the **Implemented measures (TOMs)** (technical and organizational measures).

Let's start with the overview of the add-on. Essentially, we distinguish between two organizational units that can be used to carry out the GDPR documentation. One is **Organization** and the other is **Information security domain**. An **Organization** is usually the entire company or several companies for which you want to document information security, while **Information security domains** are sub-units, for example if your departments such as `Administration` and `Production` have different information security requirements and you want to document them separately.
In the list **Controllers** on the left, click **Add** to create an organization or an information security domain, and select it.

## Processing activities

The aim of this section is to document all the necessary information about all processing activities. Here we will create a **Process** class object and fill in the categories **Processed data**, **Processing purpose and management** and, if needed, **External processors**.
We want to answer these questions in this section:

- Why do we need this process?
- What data is included?
- Whose data do we use?
- Who can access this data?
- Has a data processing agreement been signed?

First we create a new entry for **Processing activities** with **Add**. In the opened dialog, we create a **Process** class object called `Newsletter`, select it, and save the entry. The object is now linked as a processing activity of the organization. The next step is to click the info icon in the row of `Newsletter`, which opens **Details of Newsletter**. **Processed data** determines which information is processed. **Processing purpose and management** documents why this data is collected. **External processors** documents the transfer of data to external parties.

### Processed data category

A new entry is created in the **Processed data** category. Under **Title**, we specify what is being processed, for example `Sending emails`. Next, under **Data categories**, we select the kinds of data to be processed, for example `Email addresses`, `First name` and `Last name`.
These are objects of the class **Data category**; a broader scope can also be used here, for example `General data`.
We have now specified what is being processed. Under **Affected persons**, we now specify whose data is processed, for example `Customers`.

Next, under **Who can access the data?**, we document who can view this data, for example a group of people called `Team Marketing`.
Now we define the **Legal basis** on which the data is processed; it states why personal data may be processed.
The add-on offers the cases of Article 6 GDPR. In this example, we have a contract that states that we are allowed to send emails, and we have also received consent via the website.
Further information can be stored under **Legal basis description**.

Next, **Is the data collected directly from the data subject?** asks where the data was obtained from, for example from a `Partner`, or whether we collected it ourselves. In our case, we received the data directly from the customer.
If the data was not collected from the data subject, **Data origin (if not collected from the data subject)** explains where the data comes from.
The last point, **Transfer to third countries or international organisations**, refers to objects of the class **Data transfer**. Such an object documents in its category **Data transfer** the purpose of the transmission, whether the data goes to a third country, the recipients, and the guarantees under Article 49(1).

### Processing purpose and management category

The reason is documented in the **Processing purpose and management** category under **Purposes of the processing**, for example `I would like to send my customers a regular newsletter`.
Under **Deletion strategy** it is documented whether and when the processed data is deleted, for example `If a customer cancels, the e-mail address will be deleted after 2 years`.
It is important to document when data is deleted if it is no longer used.

At **Protection requirement confidentiality** it is documented how important it is that the data is kept confidential. We would declare e-mail addresses as `Normal`, as e-mail addresses, for example, are not highly sensitive data.
At **Protection requirement availability**, we document how important the availability of the data is. For email addresses, we would declare `Normal`, as the addresses are only important for sending the newsletter.
**Protection requirement integrity** documents how important the correctness of the data is. We would also declare `Normal` for e-mail addresses, as the e-mail cannot be delivered if the data is incorrect.

### External processors category

A **Data processor** can be an **Organization** or an object of the class **External data processor**. We create an **External data processor**, for example a service that sends the newsletter for us. We call this service `Ext Pro`; it is a SaaS service that sends the e-mail and manages campaigns. In the new object, we document in the category **Data processing agreement** whether a data processing agreement has been concluded and store the **Link to DPA**.

## Implemented measures (TOMs)

The aim of this section is to document all the necessary information about the implemented measures. Here we will create **Threat** and **Measure (TOM)** class objects and fill in the category **Security measure**.
In this section, we want to answer these questions:

- Which threats do we have?
- Which measures do we want to implement?
- How high is the risk?

First we create a new entry for **Implemented measures (TOMs)** with **Add**. In the opened dialog, we create a new **Measure (TOM)** class object called `Building insurance`. We do this because we want to manage risk: we assess which threats we have, such as `Fire`, and the measure we take to counter it is a `Building insurance`. While creating the entry we can also specify the **Implementation date**, for example when we obtained the `Building insurance`. We also enter the **Implementation status**, for example **Implemented**.
In addition, a responsible person can be documented under **Implementation by**; if the person is not yet documented, you can create a new **Person** class object.

The info icon in the row of the measure opens **Details of Building insurance**, from where we can document all the necessary categories.

### Risk management

The **Risk management** category is located in the **Organization** and **Information security domain** classes. Here we create and assign **Threat** class objects, like `Fire`, and assign the `Building insurance` to it under **Measures for adequate protection (Article 32 EU GDPR)**. The **Risk assessment** offers the levels `Normal`, `High` and `Very high`. A fire is not a big risk in our region, so we rate it as `Normal`. Under **Security objectives** we define what is affected if the building burns down: that is the `Availability`. Confidentiality, integrity, unlinkability, intervenability and transparency are not affected in this case. **Detailed risk analysis** takes further explanations.

### Security measure

The **Security measure** category is located in the **Measure (TOM)** class. Here we can document the **Category**, which for `Building insurance` would be `Insurance`; the values of this list are defined by you. Under **Implementation details** you describe how the measure is carried out, for example with whom you have insured the building and what specifications apply at the location, and under **Reasons** why you are carrying out the measure.

### Measure implementation status

The **Measure implementation status** category is located in the **Organization** and **Information security domain** classes and can have multiple entries. Here you document the implementation of a measure: the **Implementation status**, the **Implementation date** and who implemented it (**Implementation by**).

### Measure implementation review

The **Measure implementation review** category is located in the **Organization** and **Information security domain** classes and can have multiple entries. Here you document when the implementation has been reviewed.
We fill in the **Review date**, who has done the review (**Reviewed by**), the **Result of last review** and further **Details**.

## Export or preview the data protection protocol

Open the add-on via **Inventory > Data protection**, select the organization or information security domain, and click **Export PDF** or **Preview**.
**Preview** shows the data protection protocol in i-doit up, and **Export PDF** downloads the PDF file.
The contents of the protocol are described in [Data protection protocol](../gdpr.md#data-protection-protocol).
