## Locale collection

|     |     |
| --- | --- |
| Name | `locale` |
| Context | databse root |
| Document IDs | ISO 3166-1 alpha-2 |

The locale collection is used to separate the following data based on a locale. It contains one document per country, which in turn holds collections for our data. The documents are named based on the [ISO 3166-1 alpha-2](https://www.iso.org/iso-3166-country-codes.html) country codes.

### Document structure

A locale document mostly contains other collections. The only data stored directly in the document it self is listed here.

* `phone_prefix` *(String)*  
  The prefix used for all telephone numbers in the country. Including the "+" at the beginning.

### Example

For Germany the country code is `de`. Thus the path to all data based in Germany starts with `/locale/de`. The documents content will look like this (JSON representation of the data):
```
{
  "phone_prefix": "+49"
}
```
