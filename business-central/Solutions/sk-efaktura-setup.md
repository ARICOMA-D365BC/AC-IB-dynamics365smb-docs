---
title: ARICOMA SOLUTIONS - SK eFaktura - Setup
description: Setting up Slovak electronic invoicing (SK eFaktura) as part of SK Legislative Pack.
author: simik
date: 16/12/2026
reviewer: janousek
ms.service: dynamics-365-business-central
ms.search.keywords: Slovak, SK, e-invoicing, eFaktura, Peppol, Flowis, E-Documents
---

# SK eFaktura - setup

> Updated 23 December 2026

This page describes the settings required for sending and receiving electronic invoices in accordance with Slovak legislation. For the procedure for working with documents, see the page [SK eFaktura](sk-sk-efaktura.md).

## Prerequisites

- Business Central version 28 or 29 with the **E-Documents** module and the SK Legislative Pack extension installed.
- An account with the **Flowis** access point provider - in the test environment for testing (register at <https://test.postarflowis.sk/register>), in the production environment for live operation. For production, register through the [selection of a certified delivery service provider](https://vpds.financnasprava.sk/vyber-certifikovaneho-poskytovatela?id=121) on the Financial Administration of the Slovak Republic portal. The registration procedure is described in the [Flowis user guide](https://postarflowis.sk/wp-content/uploads/2026/06/Flowis_pouzivatelska-prirucka.pdf).
- An API key created in the Flowis portal (we recommend the OAuth2 authentication type) - you will obtain the **Account ID**, **Client ID**, and **Client Secret**.

> [!WARNING]
> Test databases often contain real customers and vendors. When testing, never send documents to the VAT registration numbers of real business partners - the document could be delivered to their live environment. Test only between companies whose VAT registration numbers you control (for example, two test companies registered in the Flowis test environment).

## Enabling extension communication

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Extension Management**, and then select the related link.
2. Select the **SK Legislative Pack** extension and open its details.
3. Turn on the **Allow HttpClient Requests** toggle.

> [!NOTE]
> In a sandbox environment, you must turn the toggle on again after every update.

## Electronic document service

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Electronic Document Services**, and then select the related link.
2. Create a new service (for example, FLOWIS) and in the **Document Format** field select **Data Exchange**. If you select the PEPPOL BIS 3 format, the Slovak specifics would not be applied.
3. Run the **Service Integration Setup** action. The **Flowis E-Postar Setup** page opens.
4. In the **Environment** field, select the test or production environment and fill in the **Account ID** and the credentials from the Flowis portal.
5. Run the **Verify Connection** action. If needed, you can renew the access token using the **Refresh Access Token** action.
6. Run the **Import Configuration** action. The action prepares the data exchange definitions and the list of supported documents for Slovak e-invoicing, and turns off **Automatic Processing** of received documents on the service.
7. Run the **Create Recurring Job Queue Entry for Approval Check** action so that the status of sent documents is checked automatically.

![Electronic document service](media/sk-efaktura-service.png "FLOWIS electronic document service")

On the Flowis E-Postar Setup page, you can also set the following:

|Field|Description|
|-|-|
|**Send E-mail as Fallback**|If the recipient is not available in the Peppol network, Flowis delivers the document by e-mail to the address from the customer card.|
|**Sales Invoice Issue Date**|*Document Date* - the document date from BC is used in the XML. *Sending Date* - the sending day is used in the XML. For details, see [SK eFaktura](sk-efaktura.md), section E-invoice issue date.|

![Flowis E-Postar Setup](media/sk-efaktura-flowis-setup.png "Flowis E-Postar Setup")

On the same page, you can set up the transfer of text lines of the document into notes in the XML (the **Merge Line Notes** and **Line Note Placement** fields).

> [!IMPORTANT]
> Receiving documents is supported only in **version 1.0** of the import process. After every Business Central update, check that version 1.0 is still set on the service (you may need to show the field through page personalization). Also check the **Supported Source Document Types** list - an update may add document types that Slovak e-invoicing does not support, and these must be removed.

If you modify the data exchange definitions and want to use the Import Configuration action again, first delete the modified definitions (or back them up). The import overwrites the definitions back to their default state.

## Workflow and send profile

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Workflows**, and then select the related link.
2. Run the **New Workflow from Template** action and select the electronic document template **Send to One Service**. If you do not see the template, run the **Refresh Microsoft Templates** action on the Workflow Templates page.
3. In the response, select the service you created (for example, FLOWIS) and turn the workflow on using the **Enabled** toggle.
4. Open **Document Sending Profiles** and create a profile in which **Printer**, **Email**, and **Disk** are set to *No* and **Electronic Document** is set to *Through Document Exchange Service* (that is, the electronic document workflow). In the **Electronic Document Workflow** field, select the workflow from the previous step.
5. If domestic customers predominate, set the profile as **Default**. For customers who are not sent an e-invoice, create a second profile without an electronic document and assign it to their card.

For more information about workflows and sending profiles, see the article [Set up electronic documents](https://learn.microsoft.com/en-us/dynamics365/business-central/finance-how-setup-edocuments).

## General Ledger Setup

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **General Ledger Setup**, and then select the related link.
2. Turn on the **SK eFaktura Required** toggle.
3. Optionally, set a filter of customers for whom an e-invoice is created (for example, **Country/Region Code** = SK). Documents of customers outside the filter are not included in e-invoicing.

> [!NOTE]
> The filter may unintentionally exclude customers who should receive an e-invoice (for example, foreign VAT payers registered in Slovakia or entities without a VAT registration number). If you do not need any restrictions, leave the filter empty and exclude individual documents using the toggle directly on the document.

## Master data

To create valid XML in the Peppol BIS Billing 3.0 format, check the following data:

|Where|What to set|
|-|-|
|Company Information, customers, vendors|**VAT Registration No.** = IČ DPH with the SK prefix (for example, SK2120705829), **Tax ID** = the Slovak DIČ, 10 digits without a prefix or spaces (for example, 2120705829), **Registration No.** (IČO) = 8 digits. The Peppol ID in the form 0245:DIČ is composed from the Tax ID.|
|Company Information|A filled-in e-mail, phone number, and contact person, bank account, and address.|
|Customers|A filled-in e-mail (used for the fallback delivery by e-mail).|
|Countries/Regions|For Slovakia, **VAT Scheme** 0245, **ISO Code** SK, and **ISO Numeric Code** 703.|
|VAT Posting Setup|A filled-in **Tax Category** for every combination: S (rates 23%, 19%, 5%), AE (reverse charge), K (supply to the EU), G (export), E (exempt), O (outside the scope of tax). For categories AE, K, G, E, and O, assign a **VAT Clause** with the exemption reason. Code Z is not used in Slovakia.|
|Payment Methods|The Peppol code according to the [UNCL4461](https://docs.peppol.eu/poacc/billing/3.0/codelist/UNCL4461/) code list - for example, 30 bank transfer, 49 direct debit, 59 SEPA direct debit.|
|Units of Measure|The **International Standard Code** according to the [UN/ECE Rec. 20](https://docs.peppol.eu/poacc/billing/3.0/codelist/UNECERec20/) code list - for example, H87 or EA for pieces.|

> [!NOTE]
> The GLN field on the customer card and the Use GLN in Electronic Documents toggle are not used for SK eFaktura.

## Receiving documents

The receiving behavior is set on the electronic document service card on the **Import** FastTab (automatic import and its interval, automatic processing, receiving company verification, searching for items and accounts). For a description of the individual fields, see the article [Set up electronic documents](https://learn.microsoft.com/en-us/dynamics365/business-central/finance-how-setup-edocuments).

We recommend:

- On the **Purchases & Payables Setup** page, fill in the default debit account for lines that do not contain an item, and also the credit account for credit memos and negative lines. Without them, a purchase document is not created from lines without an item.
- On the vendor card, check the **Receive E-Document To** field. The default value is *Purchase Order*, so switch vendors of services and overhead to *Purchase Invoice*. For purchasing goods on an order, leave *Purchase Order*.
- At the start of operation, leave **Automatic Processing** turned off (this is how it is set after the Import Configuration action). An accountant checks the received electronic document and creates the purchase document using the **Reprocess Document** action.

> [!NOTE]
> Set the time and interval of the automatic import in the **Import Start Time** and **Minutes Between Runs** fields, which are displayed after you turn on **Automatic Import**. The Batch Start Time field belongs to batch export, which is not used for SK eFaktura.

## Self-billing

Self-billing is supported from Business Central version 29 and only for sending.

1. If the service is already set up, run the **Import Configuration** action again on the Flowis E-Postar Setup page so that the definition for self-billing is loaded.
2. On the vendor card, turn on **Self-Billing Agreement** and fill in the number series in the **Self-Billing Invoice Nos.** field.
3. On the vendor card and in Company Information, open **E-Document Service Participation**, select the FLOWIS service, and enter the Tax ID (of the vendor and of your company, respectively) as the **Participant Identifier**.
4. In **Report Selection - Purchase**, check the report for the usage *Self-Billing Invoice* with **Use for E-mail Attachment** turned on.

## Permissions

The permissions for e-invoicing are part of the SK Legislative Pack permission sets. For an overview of the sets, see the page [SK Legislative Pack](sk-legislative-pack.md).

## See also

[SK eFaktura](sk-efaktura.md)  
[SK Legislative Pack](sk-legislative-pack.md)  
[ARICOMA Solutions](solutions.md)  
[Set up electronic documents (Microsoft Learn)](https://learn.microsoft.com/en-us/dynamics365/business-central/finance-how-setup-edocuments)
