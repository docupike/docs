# Creating custom categories

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten from the code of `4.0.0-rc.5` (`js/src/pages/Settings/Category`, `js/src/modules/CmdbConfiguration`) and the documentation instance (4.0.0-rc.4, 2026-12-10). The example category was built in the Category Builder but not saved. This page and [Category Builder](category-builder.md) overlap; a merge is proposed in the findings, the navigation was not changed. -->

Custom categories let you document information that the categories of i-doit up do not cover, for example the details of a maintenance contract or a compliance attestation.
This page walks through the complete process with an example: create the category, add attributes, assign classes, and check the result on an object.
The screen itself is described in [Category Builder](category-builder.md).

## Requirements

- The right **Manage Categories** in the **CMDB** rights, see [Rights and permissions](rights-and-permissions.md).
- To assign the category to classes on the class page instead of in the Category Builder: the right **Manage Classes**.
- A license that still allows **Custom categories** and **Custom properties**, see [Licenses](licenses.md#metrics-of-i-doit-up).

## Plan the category

Decide three things before you start, because the first one cannot be changed later:

1. **Single value or multi value:** Does an object have exactly one set of these values (**Single value**), or a list of entries (**Multi value**)?
    A maintenance contract per server is single value; several contacts per contract are multi value.
    See [Single-value vs multi-value categories](../user/basics/categories-and-attributes.md#single-value-vs-multi-value-categories).
2. **Attributes and their types:** Which fields do users fill in, and which [attribute type](category-builder.md#attribute-types) fits each field?
3. **Classes:** On which [classes](../user/basics/classes.md) should the category appear?

## Create the category

The example creates the category _Maintenance contract_ with a contract number, a start date, and the yearly costs.

1. Open **Settings** from the user menu (top right) and go to **CMDB Configuration > Categories**.
2. Click **New category +**.
    The Category Builder opens with the heading **Create category**.
3. Enter the **Name**, for example _Maintenance contract_.
4. Leave **Type** on **Single value**, or choose **Multi value**.
    The type is locked as soon as the first attribute exists.
5. Under **Classes**, select the classes whose objects should show the category, for example _Server_.
6. Under **Add attribute to category**, click the button of an attribute type, for example **Short text**.
7. On the right, enter the **Attribute title**, for example _Contract number_.
    Optionally set validations, for example **Mark as required. Field cannot be blank.**, see [Attribute validation](attribute-validation.md).
8. Repeat steps 6 and 7 for the other attributes, for example **Date** for _Contract start_ and **Currency** for _Yearly costs_.
9. Drag the attributes into the order in which users should see them.
10. Click **Save**.

![The Category Builder while creating the category "Maintenance contract". The middle area contains a Date attribute, a Number attribute, and a Short text attribute titled "Contract number"; the Short text attribute is selected and its Attribute Settings with the validations are shown on the right.](../img/admin/category-builder-attribute.png)

The notification **Category created** confirms the save.

## Check the result

1. In **Settings > CMDB Configuration > Categories**, select the new category.
    It is listed under **Assigned to classes** if you selected classes, otherwise under **Not yet assigned to classes**.
    The number next to the name is the number of attributes.
2. Open an object of one of the assigned classes.
    The category appears among the categories of the object, see [Object details page](../user/basics/object-details.md).

## Change the category later

Select the category in **Settings > CMDB Configuration > Categories** and click **Edit category**.
You can rename it, add, reorder, hide, or remove attributes, and change the classes, see [Category Builder](category-builder.md).
The type stays as it is once the category has attributes.

To add the category to a class from the class side, see [Create custom classes](custom-classes.md#add-or-remove-categories).

## Delete a custom category

A custom category can only be deleted when no object uses it.

1. In **Settings > CMDB Configuration > Categories**, hover over the category and click the trash icon, or select the category first.
2. The dialog **Delete category** shows how many objects use the category (_The category you want to delete is used in … objects._):
    - If objects use it, the dialog adds _You can only delete the category when it is not used in any objects._ and offers only **Cancel**.
    - Otherwise, it asks _Do you really want to remove this category?_. Click **Delete**.

Categories that ship with i-doit up show no trash icon.
See [Manage classes and collections](class-collection-management.md#categories).

<!-- REVIEW (`cpm358`, 2026-12-10): the category delete dialog uses `DeleteClassificationPopup.js` (via `DeleteCategoryPopup.js`); its texts were taken from that component and the translation keys `modules.settings.cmdb-configuration.categories.*`, the dialog was not opened, because the only custom category on the instance is the internal `relation.object`. -->

## Further readings

- [Category Builder](category-builder.md)
- [Attribute validation](attribute-validation.md)
- [Categories and attributes](../user/basics/categories-and-attributes.md)
- [Manage classes and collections](class-collection-management.md)
