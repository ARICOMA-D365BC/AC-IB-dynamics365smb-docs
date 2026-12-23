---
title: ARICOMA SOLUTIONS - SK eFaktura
description: Slovak electronic invoicing (SK eFaktura) as part of SK Legislative Pack - sending and receiving e-invoices through the Peppol network.
author: simik
date: 16/12/2026
reviewer: janousek
ms.service: dynamics-365-business-central
ms.search.keywords: Slovak, SK, e-invoicing, eFaktura, Peppol, Flowis, E-Documents
---

# SK eFaktura

> Updated 23 December 2026

From 1 January 2027, entities in Slovakia are required to issue and receive electronic invoices. SK Legislative Pack extends the **E-Documents** module in Business Central with the Slovak e-invoice requirements in the **Peppol BIS Billing 3.0** format and with an integration to the **Flowis** e-mail/access point provider, which delivers and receives documents through the **Peppol** network.

## Benefits

- Automatic sending of the e-invoice immediately after the document is posted.
- Slovak e-invoice requirements, including advance tax documents and VAT in a foreign currency.
- Delivery status overview directly in Business Central.
- Receiving vendor e-invoices and creating purchase documents.

## Supported documents

|Direction|Documents|
|-|-|
|Sending|Sales invoice, sales credit memo, service invoice, sales advance tax document, sales advance credit memo, self-billing purchase invoice and credit memo (BC 29)|
|Receiving|Purchase invoice, purchase credit memo|

Before first use, you must complete the setup described on the page [SK eFaktura - setup](sk-efaktura-setup.md).

## Sending a document

Create and post sales documents in the usual way. After posting (using either **Post** or **Post and Send**), an electronic document is created automatically, the XML is generated, and it is sent to the Flowis service.

The following fields are available on invoices and credit memos:

|Field|Description|
|-|-|
|**Peppol Document Type**|Document type according to the [UNCL1001](https://docs.peppol.eu/poacc/billing/3.0/codelist/UNCL1001-inv/) code list. It is prefilled with the default value (for example, 380 for an invoice). Change it only for specific documents.|
|**Do Not Send SK eFaktura**|Excludes the document from electronic invoicing (for example, internal corrections).|

![Sales invoice with SK eFaktura fields](media/sk-efaktura-sales-invoice.png "Sales invoice - Peppol Document Type and Do Not Send SK eFaktura")

> [!WARNING]
> Do not use the **Do Not Send SK eFaktura** toggle on VAT documents that are subject to mandatory e-invoicing. The document would not be sent, which is in conflict with Slovak legislation.

Correct a posted invoice using the standard actions **Correct**, **Cancel**, or **Create Corrective Credit Memo**. The resulting credit memo is sent in the same way as an invoice.

### Electronic document status

Open the electronic document from the action bar of the posted document or from the **Electronic Documents** list. The card shows:

- The document **Status** in Business Central - *In Progress*, *Processed*, *Error*.
- The status with respect to the service in the information pane - for example *Exported*, *Sent*, *Approved*, *Sending error*.
- **Document Logs** (XML creation and sending) and **Integration Logs** (communication with the Flowis service).

![Electronic document card](media/sk-efaktura-edocument.png "Electronic document card")

The delivery confirmation is retrieved automatically by a job queue entry. You can retrieve it manually using the **Get Approval** action.

If you run sending again on a posted document that has already been sent successfully, the system does not send it a second time and displays a warning.

## Advances

- An advance tax document is created and sent after the advance payment is posted (with automatic VAT posting enabled). If you do not use automatic posting, post the tax document manually.
- The final invoice with the advances deducted is sent after the sales invoice with attached advances is posted. The XML contains a reference to the advance tax documents.
- Create the advance credit memo on the lines of the sales advance invoice using the **Post Tax Credit Memo** action.

> [!NOTE]
> Electronic documents do not support the **Close Advance** function; do not use it for an advance credit memo. Purchase advances and the refund of an overpaid purchase advance are not supported.

## E-invoice issue date

The Financial Administration of the Slovak Republic requires that the issue date of an electronic invoice match the day it is sent.

- **Tax document for a received payment and credit memo for an advance** - the issue date in the XML is always the sending day. The taxable supply date and the posting date do not change.
- **Invoices and credit memos** - governed by the **Sales Invoice Issue Date** setting (document date or sending date).
- You can see the date actually sent on the electronic document in the **Issue Date of Sent Document** field. If it differs from the sending day, a warning is shown on the document. The warning does not block sending.

## Self-billing

From Business Central version 29, you can send self-billing documents. Create a self-billing invoice as a purchase invoice for a vendor with the self-billing agreement enabled, and a credit memo as a purchase credit memo (manually or using the **Correct** action). The document type (389 and 261 respectively) is filled in automatically.

On a credit memo, always specify a reference to the original self-billing invoice. The vendor must have receiving of self-billing documents active with their access point provider.

## Receiving documents

Received documents are downloaded from the Flowis service automatically at the configured interval, or manually using the **Receive** action on the electronic document service. You can find them in the **Electronic Documents** list (filter **Incoming**).

Further processing follows the standard behavior based on the service setup and the vendor card - a purchase invoice is created from the electronic document, or the document is matched to a purchase order. See the article [Use electronic documents in purchasing](https://learn.microsoft.com/en-us/dynamics365/business-central/finance-how-use-edocuments-purchase) for the procedure.

- **Unknown vendor** - the vendor is searched for by the vendor number stated in the XML, the GLN, and the VAT registration number (the **VAT Registration No.** field). Only if the XML contains neither a VAT registration number nor a GLN does the search use the IBAN, phone number, and finally the name and address. The company registration number (IČO) is not used in the search. If the vendor does not exist, the system does not create it. Create a vendor card with the VAT registration number from the invoice and run the **Reprocess Document** action on the electronic document.
- **Lines without items** - the account is looked up first in **Text-to-Account Mapping** for the given vendor, then in the mapping without a vendor, and finally the default debit account from Purchases & Payables Setup is used (for credit memos and negative lines, the credit account).
- **Matching to an order** - an item line can be matched only to a quantity that has been received and not yet invoiced. Post the receipt before matching.

> [!NOTE]
> Tax documents for a received payment and self-billing documents cannot be received electronically. Check their receipt directly in the access point provider's portal.

## Troubleshooting

An **export error** means the XML was not created - the cause is almost always missing data in the setup or master data (see details in the error messages and Document Logs). With a **sending error**, the XML was created but the Flowis service or the Peppol network rejected it (see details in Integration Logs).

Do not cancel the posted document. Fix the cause, run the **Recreate Document** action on the electronic document card, and then the **Send Document** action (the workflow is not triggered on re-creation).

If the error message does not make clear which data is missing, download the XML from Document Logs and check it in a Peppol validator (for example <https://epostak.sk/peppol-validator>).

|Symptom|Solution|
|-|-|
|The electronic document was not created after posting|Check the customer's sending profile, the **Do Not Send SK eFaktura** toggle on the document, and the filter in General Ledger Setup.|
|Tax category or exemption reason is missing|Fill in the **Tax Category** and **VAT Clause** in VAT Posting Setup.|
|The XML contains an invalid unit of measure code|Fill in the **International Standard Code** on the unit of measure.|
|Recipient not found in the Peppol network|Check the customer's **Tax ID** (10 digits without the SK prefix), or enable the fallback delivery by e-mail.|
|Error caused by empty contact details|Fill in the e-mail, phone number, and contact person in Company Information.|
|Connection check fails or returns 403|Check that the account ID and credentials belong to the selected environment (test/production) and to the company's VAT registration number. Then use **Refresh Access Token** and **Verify Connection**.|
|422 invalid_xml after an update|Update the data exchange definitions using the **Import Configuration** action.|
|The sending or receiving job queue entry ends with an error|The jobs must run under a user with the appropriate license and permissions.|

## Limitations

- E-invoice attachments can only be in PDF, XLSX, CSV, PNG, JPEG, or ODS format. The total XML size must not exceed 2 MB (attachments approx. up to 1.4 MB).
- A standalone text line cannot be sent as an invoice line. Text lines can be carried over into the note of the adjacent item line (the **Merge Line Notes** field in Flowis E-Postar Setup).
- Lines with the same item are merged into a single line in the XML.
- Batch export is not supported in the Peppol network. For deferred sending, modify the workflow so that it only exports the document, and then send the document manually using the **Send Document** action on the electronic document card.

## See also

[SK eFaktura - setup](sk-efaktura-setup.md)  
[SK Legislative Pack](sk-legislative-pack.md)  
[ARICOMA Solutions](solutions.md)  
[Electronic documents overview (Microsoft Learn)](https://learn.microsoft.com/en-us/dynamics365/business-central/finance-edocuments-overview)
