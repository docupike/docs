---
title: Attribute validation
description: Validations are additive. Logical conflicts in validations can prevent users from adding values to this attribute.
lang: en
---

# Attribute validation

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten from the code of `4.0.0-rc.5` (`GET /api/v2/property-type` on the documentation instance, `CqrsIntegrationBundle/ValidationType`, `js/src/pages/Settings/Category/components/AttributeSettingsSidebar`, translation keys `categoryBuilder.attributeSettings.validation-rules` and `validator`) and the documentation instance (4.0.0-rc.4, 2026-12-10). No validation was saved; the error messages are taken from the translation file, not seen on an object. -->

A CMDB is only useful if its data has a known quality.
Validations make sure that values entered in an attribute follow your rules, for example a naming scheme for host names, a mandatory contract number, or a date that must not lie in the past.
Ideally, these rules come from your Configuration Management Plan (CMP).

This page describes which validations exist, for which attribute types, and how they behave.

## Requirements

- **License:** The metric **Validation** must be part of your license, see [Licenses](licenses.md#metrics-of-i-doit-up).
    Without it, the Category Builder does not show the **Validations** section.
- **Right:** **Manage Categories** in the **CMDB** rights, because validations are set in the [Category Builder](category-builder.md).

## Set validations

1. Open **Settings** from the user menu (top right) and go to **CMDB Configuration > Categories**.
2. Select the category and click **Edit category**, or create a new category with **New category +**.
3. Click the attribute in the middle area.
4. On the right, below the **Attribute Settings**, set the rules in the section **Validations**.
5. Click **Save**.

Validations can be set for custom attributes and for the attributes that ship with i-doit up.
They take effect for every new or changed value; users see the error message at the field and cannot save the entry until the value meets all rules.

![The Attribute Settings of a Short text attribute titled "Contract number". Below the fields Attribute title, Prefix, and Suffix and the check boxes Hide attribute and Disable attribute is the section Validations with the text "Validations are additive. Logical conflicts in validations can prevent users from adding values to this attribute." It contains the General validations "Mark as required" and "Mark as unique", the Operator validations Minimum Length and Maximum Length, and under Other validations the field Regular expression between two slashes and the check box Case insensitive.](../img/admin/attribute-validation-text.png)

<!-- REVIEW (`cpm358`, 2026-12-10): whether existing values that violate a newly added rule are flagged, and whether imports and the API are checked as well, was not tested (needs saved data). The server-side check runs in `PropertyTypes::validate()`, which suggests that API writes are validated too. -->

## Validations are additive

All rules of an attribute apply at the same time.
A value must meet every rule.
Contradicting rules, for example **Minimum Length** 10 and **Maximum Length** 5, make it impossible to enter any value.
i-doit up does not check the rules for such conflicts.

## Validation groups

The section **Validations** groups the rules into three groups.

### General validations

| Rule | Effect | Message for users |
|---|---|---|
| **Mark as required. Field cannot be blank.** | The attribute must have a value. | _This field should not be empty._ |
| **Mark as unique. Any value given must be unique for this attribute.** | No other entry in the active tenant may have the same value in this attribute. Empty values are not compared. | _Value must be unique. Given value already exists._ |

### Operator validations

| Rule | For types | Effect | Message for users |
|---|---|---|---|
| **Minimum Length**, **Maximum Length** | Short text | Number of characters. A value with exactly the minimum or maximum length is accepted. | _Minimum length is …_ / _Maximum length is …_ |
| **Greater than**, **Smaller than** | Number, Currency | The value must be greater or smaller than the given number; the number itself is not accepted. | _Value should be greater than …_ / _Value should be smaller than …_ |
| **Equal to**, **Not equal to** | Currency | The value must be, or must not be, exactly the given amount. | _Value must be equal to …_ / _Value can not be equal to …_ |
| **Later than**, **Earlier than** | Date, Time, Date and time | The value must lie after or before the given date or time. | for example _Date must be later than …_ / _Date must be earlier than …_ |

<!-- REVIEW (`cpm358`, 2026-12-10): for the type Date, the code accepts a date that equals "Later than" but rejects one that equals "Earlier than" (`GreaterLessThanDateType.php`: error if `greaterThan > value`, but if `lessThan <= value`). Development should decide whether "Later than" is meant to be exclusive; reported in the findings. -->

### Other validations

| Rule | For types | Effect | Message for users |
|---|---|---|---|
| **Regular expression** | Short text, Long text, Masked text, Number, Date, Time, Currency, Single select pulldown | The value must match the pattern. **Case insensitive** ignores upper and lower case. Empty values are not checked; combine with **Mark as required** if the field must be filled. | _Value must match regular expression …_ |
| **Day of the week** | Date | The date must fall on one of the selected weekdays (Monday to Sunday). | _Selected day must be one of … or …_ / _Selected day must be a …_ |

For a **Single select pulldown**, the regular expression is checked against the label of the selected option.

## Validations per attribute type

Not every rule is available for every attribute type.
The Category Builder only offers the rules of the selected type:

| Attribute type | Required | Unique | Operator validations | Regular expression | Day of the week |
|---|---|---|---|---|---|
| Short text | yes | yes | Minimum Length, Maximum Length | yes | |
| Long text | yes | yes | | yes | |
| Masked text | yes | yes | | yes | |
| Url | yes | | | | |
| E-Mail | yes | | | | |
| Number | yes | yes | Greater than, Smaller than | yes | |
| Date | yes | yes | Later than, Earlier than | yes | yes |
| Time | yes | yes | Later than, Earlier than | yes | |
| Date and time | yes | yes | Later than, Earlier than | | |
| Currency | yes | yes | Greater than, Smaller than, Equal to, Not equal to | yes | |
| Phone | yes | | | | |
| Dialog+, Multi dialog+ | yes | | | | |
| Single select pulldown | yes | yes | | yes | |
| Multi select pulldown | yes | | | | |
| Single object | yes | yes | | | |
| Multi object | yes | | | | |
| True/False | yes | | | | |
| Color | yes | yes | | | |

![The Attribute Settings of a Date attribute. The section Validations offers "Mark as required" and "Mark as unique", the Operator validations "Later than" and "Earlier than" with a date picker each, and under Other validations the field Regular expression with the check box Case insensitive and the selection "Day of the week".](../img/admin/attribute-validation-date.png)

## Regular expressions

i-doit up checks regular expressions with PHP's [PCRE](https://www.php.net/manual/en/reference.pcre.pattern.syntax.php) functions.
Enter the pattern without delimiters: the field already shows the slashes, and i-doit up adds them when checking.
Write a slash inside the pattern as `\/`.
Test the pattern in advance, for example on [regex101](https://regex101.com/) with the flavor _PCRE2 (PHP)_.

Examples:

| Purpose | Pattern |
|---|---|
| Host name in the form `srv-` followed by three digits | `^srv-[0-9]{3}$` |
| Contract number of two capital letters, a hyphen, and six digits | `^[A-Z]{2}-[0-9]{6}$` |
| Value must not contain spaces | `^\S+$` |

<!-- REVIEW (`cpm358`, 2026-12-10): `RegexType::buildRegex()` (line 99) calls `str_ends_with('/', $regex)` with swapped arguments, so a closing slash is always appended. A pattern entered with its own slashes, for example `/^srv/`, becomes `/^srv//`, which PHP rejects as invalid; such a rule then never reports an error. Hence the advice to enter patterns without delimiters. Reported in the findings. -->

## Further readings

- [Category Builder](category-builder.md)
- [Creating custom categories](custom-categories.md)
- [Categories and attributes](../user/basics/categories-and-attributes.md)
- [Licenses](licenses.md)
