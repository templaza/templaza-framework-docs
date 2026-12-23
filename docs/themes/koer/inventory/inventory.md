---
sidebar_position: 1
---
# Inventory Page

We built the inventory data with Advanced Products plugin, so you should make sure this plugin is installed on your site.

> This page is not included in the page list because it is created by a custom link.


## 1.Create product branches

**Creating a product branch is compulsory**, so you should not miss this step. Please go to WP-admin > Advanced Products > Branch

On the left, you will see a form to create a new branch, let's enter the branch name and other info. 

Group field assignment: You should assign the branch to one or more custom group fields that are (are) created in the Custom Group Field section. 

![Inventory](./img/add-branch.jpeg)

## 2.Create custom field groups

Advanced Products uses field groups to attach fields to each product. 

* Please go to WP-admin > Advanced Products > Custom Field Group
* You will see a form on the left to create a new Field Group. Enter the name of the field group and other info.
* Associated Branch: Select one or more branches that connect with the field groups.

![Inventory](./img/add-field-group.jpeg)

## 3.Create product's custom fields

To create new custom fields, you should go to WP-admin > Advanced Products > Custom Fields > Add New

* Input a field label, and choose a field type.
* Required? Choose Yes if this field is compulsory, otherwise, choose No.
* Icon: choose an icon for the field. Leave it blank if you uploaded an icon image.
* Icon image: upload an icon image for the field chosen to be displayed in the listing view.

Icon image will be displayed on the list view like this: 

![Inventory](./img/inventory-view.jpeg)

### 3.1 Many different field types

The available field types include text, number, email, select, checkbox, radio button, image, file, gallery, date picker and Google Map. See [Custom Fields](../../../advanced-product/custom-fields.md#many-field-types) for the full list.

### 3.2 Custom field groups assignment

Besides protected custom fields (Video, Gallery, Category, Branch, and Price), all new custom fields created should be assigned to specific field groups. 

![Inventory](./img/group-assign.jpeg)

### 3.3 Configure field display

By configuring the field display options, you can decide whether the custom field is shown in the listing view and search view or not. 

![Inventory](./img/field-display.jpeg)

Choose to display the field in listing and search view

