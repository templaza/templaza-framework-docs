---
sidebar_position: 5
---

# Custom Categories

Advanced Products comes with two built-in ways to group products: Branch and Category. Custom categories let you add your own, such as Location, Service or Destination.

## Add a new custom category

Go to **WP-admin > Advanced Products > Custom Categories > Add New**, then fill in the fields below. All of them are required except **Associate To**.

* **Title:** The name shown in the list of custom categories. It is also used as the label of the custom field that is created for this category.
* **Plural name:** For example, Locations.
* **Singular name:** For example, Location.
* **Slug:** The internal name of the category. Use lower-case letters without spaces, and keep it unique.
* **Associate To:** Links this category to Branch, Category or another custom category. When you add a term, you can then choose which branches or categories it belongs to. Leave it empty if you don't need a link.

Click **Publish** to save.

## Add terms and use them in products

1. After saving, the new category gets its own item in the **Advanced Products** menu. Open it to add terms, for example Hanoi or Paris for a Location category.
2. A matching custom field is created automatically in **Advanced Products > Custom Fields**. Open it to assign it to a field group and to choose where it is displayed. See [Custom Fields](./custom-fields.md).

:::warning

Moving a custom category to the trash also moves its matching custom field to the trash.

:::
