---
title: Attribute Tool
description: Attribute Tool - bulk management of item attributes
author: Janousek
service: dynamics-365-business-central
search.keywords: Czech, Attribute Tool, additional functions
---

> Updated: 22.12.2026

# Attribute Tool

The **Attribute Tool** module is an extension for bulk work with item attributes. Instead of entering attributes on each item separately, you can add, edit, or delete them for all items on a single page. The tool also includes export and import of attributes to and from an Excel file. It works not only with item attributes but also with **item category** attributes, and attribute values can be **synchronized automatically with fields on the item card**.

The functionality is available on the **Attribute Tool** page, from which the individual attribute functions are started. The page also provides the **Item Details**, **Picture**, and **Item Attributes** information panes for the currently selected line.

> [!NOTE]
> The **Attribute Tool** page works with data loaded into a temporary table. Changes are written to the attributes only after you select the **Write Data** icon.

Attribute Tool is also available in the ARICOMA modules navigation menu, where the **Attribute Tool** section contains a link to the **Attribute Tool** page and a **Reports** subsection with the **Export Attributes** report.

## Creating new attributes

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Attribute Tool**, and then select the related link.
2. On the **Attribute Tool** page, select the **New** icon.
3. In the **Target Type for New Lines** field, select whether the new lines belong to an **Item** or an **Item Category**.
4. Enter the **Item No.** (for an item category, the category code), the **Attribute Name**, and the **Attribute Value**. The unit of measure is filled in from the attribute definition.
5. The value **Create** is added automatically to the **Action** field.
6. Now select the **Write Data** icon.

![Create New](media/CreateNew.png)

To verify, you can open the **Items** page (or **Item Categories**) and check the attributes you entered.

> [!NOTE]
> If you do not select the target type, the system does not add the new line and displays an error. After data is loaded, the target type is set automatically according to the loaded records.

## Editing existing attributes

Once attributes have been created, you can edit or delete them.
First, however, you need to display the existing attributes as follows (item attributes and item category attributes are loaded separately):

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Attribute Tool**, and then select the related link.
2. On the **Attribute Tool** page, select the **Load Item Data** icon. You can now filter which item attributes to load by item or by attribute name.
3. After filtering, select **OK**.

![Filter Attributes](media/FilterAttributes.png)

You can edit the displayed data freely. If you want to change the value of an item attribute, change the value in the **Attribute Value** field and the system automatically changes the value of the action field to **Modify**. If you want to delete the attribute, change the value of the action field to **Delete**. You can set the action for selected lines in bulk using the **Set to Modify** and **Set to Delete** icons. Once all your changes are made, select the **Write Data** icon to apply the changes to the item data.

> [!NOTE]
> If you do not select the **Write Data** icon, the data remains unchanged. Loading data using the **Load Item Data** or **Load Item Category Data** icon automatically overwrites the data already on the page, and it is not applied to the item attributes.

![Changes](media/Changes.png)

If you want to delete several item attributes in bulk, select the **Three dots** on one of the records and then select **Select more**. This lets you select multiple records by selecting the **Circle** in front of each record. Once you have selected all the required records, select the **Set to Delete** icon, which sets the action field of the selected records to **Delete**. To apply the changes, select the **Write Data** icon again.

![Set To Delete](media/SetToDelete.png)

## Item category attributes

In addition to item attributes, you can manage **item category** attributes in the same way.

1. On the **Attribute Management** page, select the **Load Item Category Data** icon.
2. Enter filters by **Code**, **Description**, or **Parent Category**, and optionally by **Attribute Name** and **Attribute Value**.
3. Select **OK**.

The page displays the attributes entered for the selected item categories. In this case, the **Item No.** field contains the item category code. You edit the displayed data the same way as for items: changing a value sets the action to **Modify**, the **Delete** action or the **Set to Delete** icon removes the attribute, and you add new attributes using the **New** icon with the target type **Item Category**. The changes are again confirmed with the **Write Data** icon.

> [!NOTE]
> On a single **Attribute Management** page, you can work with either items or item categories. The target type is set automatically after data is loaded and cannot be changed while data is loaded on the page.

## Editing attributes in Excel

Another way to edit attributes is by using Excel.

As described in the previous section, you can again filter and load the data in Business Central. You can export this data to an Excel file using the **Export Data** icon. Alternatively, you can select **Export Data** without filtering and loading data first, which gives you an Excel file with the layout for attribute management.

![Excel Attributes](media/ExcelAttributes.png)

In the Excel file, you can edit the values as needed, then select the **Import Item Attribute Data** icon in Business Central (for item categories, the **Import Item Category Attribute Data** icon) and upload the Excel file. After the upload, the data is displayed in Business Central. The value of the **Action** field is determined by the value you entered in Excel. If you did not enter one, it is set according to the changes made to the given attribute. For example, if you enter the item number and the name of an existing item attribute but enter an attribute value different from the current one, the field value is automatically changed to **Modify**.

During import, the system validates the lines. If the item number, item category, or attribute does not exist in Business Central, the **Action** field is set to **Item No. does not exist**, **Item category does not exist**, or **Attribute does not exist**. Such lines must be corrected or removed before writing.

You can review and edit the imported data. After the review, select the **Write Data** icon and the data is written to the item (or item category).

The export of attributes to Excel is also available as the **Export Attributes** report in the ARICOMA modules navigation menu.

![Imported Attributes](media/ImportedAttributes.png)

## Translating attribute values

On the **Item Attribute Values** page, the **Translate Value** action is available. It displays the text values of the selected attribute on the **Item Attribute Value Translations** page, where you can add their translations. Only values of type text and option are displayed; numeric and date values are not displayed.

## Synchronizing attributes with fields on the item card

The values of selected attributes can be transferred to specific fields on the item card (for example, a field added by an extension) and vice versa. This way, a change is entered in one place only. Synchronization works **in one direction (either way)** as well as **bidirectionally**.

### Setting up synchronization

1. Select the ![Lightbulb that opens the Tell Me feature](media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Item Attribute Sync Setup**, and then select the related link.
2. Add a line for each attribute that you want to synchronize.
3. In the **Item Attribute ID** field, select the item attribute. The **Item Attribute Name** is filled in automatically.
4. In the **Field No.** field, select a field on the item card (the Item table). The **Field Name** is filled in automatically. The **Table No.** field is set automatically; synchronization works only with the Item table.
5. In the **Sync Direction** field, select where the value is transferred:
   - **Attribute to Field** – the attribute value is written to the field on the item card.
   - **Field to Attribute** – the value of the field on the item card is written to the item attribute.
   - **Bidirectional** – the value is transferred in both directions.
6. Depending on the direction, adjust the other fields on the line if needed:

| Field | Applies to | Meaning |
|---|---|---|
| **Missing Option Value** | Field to Attribute, attribute of type Option | Determines what happens when the field value does not exist among the attribute values: **Error** (an error is displayed), **Skip** (the item is not changed), **Create** (the value is created for the attribute). For attributes of other types, the missing value is always created. |
| **Batch Source** | Bidirectional | Determines which side is correct during bulk synchronization: **Attribute** (the field is overwritten), or **Field** (the attribute is overwritten). |
| **On Attribute Removal** | Attribute to Field, Bidirectional | When the attribute is removed from an item, the field value is cleared. The value **Keep Value** leaves the field unchanged. |
| **Disable Immediate Sync** | Field to Attribute, Bidirectional | A change to the field on the item card is not transferred to the attribute immediately, but only during bulk synchronization. |

![Item Attribute Sync Setup](media/attribut-tool-synchro.png)

> [!NOTE]
> One field can be populated from one attribute, and one attribute can be populated from one field. The system also checks that the attribute type matches the field type. For example, a decimal number cannot be written to an integer field. If this is not satisfied, an error is displayed when the line is entered.

You can select fields of type text, code, boolean, option (including enum types), integer, decimal, and date. FlowFields, FlowFilters, binary fields, and fields marked as removed cannot be selected. Option values are matched by the name or caption of the value.

### From attribute to field

When an attribute value is added or changed on an item, the value is written immediately to the configured field on the item card. Numbers and dates are taken from the numeric value and the date value, so the user's regional settings do not matter. The value is written to the field only if it differs from the existing one. Removing the attribute clears the field (numeric fields are set to zero), unless **Keep Value** is set on the line.

### From field to attribute

When a field on the item card is changed, the value is written immediately to the item attribute. When a new item is created, all configured fields are transferred; when an item is edited, only the fields that changed are transferred.

- If the field is empty, the attribute is removed from the item. An empty field means empty text, zero, an empty date, and the first option value.
- If the field contains a value, the item receives the corresponding attribute value. If no such value exists, it is created (for an attribute of type Option, according to the **Missing Option Value** setting).
- Existing attribute values are not renamed, because they may be used by other items. If the value changes on an item, a different value is assigned.
- Blocked attributes are skipped.

> [!NOTE]
> Immediate synchronization from field to attribute runs on every item change, but it is skipped for users without the Attribute Tool permission set. It also occurs for writes from code and from import. The synchronization write itself does not trigger further synchronization, so no loop arises on bidirectional lines.

### Bulk and manual synchronization

- **On the item card** – the **Synchronize Item Attributes** action synchronizes a single item according to the setup of each line. The **Populate Attributes from Fields** action writes field values to attributes. It is displayed only if at least one line has the direction **Field to Attribute** or **Bidirectional**.
- **In bulk** – the **Bulk Synchronize All Items** action on the **Item Attribute Sync Setup** page goes through all items according to the line setup. For bidirectional lines, **Batch Source** decides.
- **Using a report** – the **Synchronize Item Attributes** report lets you restrict items by filters on item number, item category, type, vendor number, or manufacturer code. In the **Direction** field, select **According to Setup**, or only one direction (attribute to field, field to attribute). When a specific direction is selected, all lines that write in that direction are processed, including bidirectional ones. The report requires at least one setup line.
- **Periodically** – the **Schedule Periodic Synchronization** action creates a job queue entry that synchronizes all items according to the setup every night (between 3:00 and 4:59). After it is created, the job queue entry can be displayed right away. In the **Parameter** field of the entry, you can restrict the direction with the value `ATTR2FIELD` (attribute to field) or `FIELD2ATTR` (field to attribute). An empty parameter means the direction according to the line setup, and any other value causes an error.

An error on one item does not stop bulk synchronization. The item is processed separately and the error is logged. When finished, the number of processed items is displayed, and if there were errors, you can display their list with the item number, attribute, field, and the value that could not be written.

> [!NOTE]
> Synchronization applies only to item attributes. Item category attributes are not synchronized with fields.

**See also**

[Work with item attributes](https://learn.microsoft.com/en-us/dynamics365/business-central/inventory-how-work-item-attributes)
