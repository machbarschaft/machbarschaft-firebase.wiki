We use the Firebase Cloud Firestore as the central element in our architecture to save processed data from Twilio and make it accessible to the Android and iOS apps.

# Data structure

Most of the data stored is linked to the locale (country) that it was generated in. Thus we separate the data in different locale based collections. Within each of the locale based collections the structure of the data is the same.

As a general naming scheme for all collections, documents and fields we use the all_lower_case scheme where multiple words are separated by an underscore.

Each of the collections in our Firestore database has its own section below explaining its content. The structure of each document within a collection is defined by naming the key of a field, as well as its type and an explanation of how to interpret the contents of the field. Since a NoSQL database does not enforce the structure of its data, all clients working with the database must ensure that they stick to the structures defined below.

## Locale collection

The `locale` collection is used to separate the following data based on a locale. It contains one document per country, which in turn holds collections for our data. The documents are named based on the [ISO 3166-1 alpha-2](https://www.iso.org/iso-3166-country-codes.html) country codes.

### Document structure

A locale document mostly contains other collections. The only data stored directly in the document it self is listed here.

* `country_code` *(String)*  
  The code used for all telephone numbers in the country. Including the "+" at the beginning.

### Example

For Germany the country code is `de`. Thus the path to all data based in Germany starts with `/locale/de`. The documents content will look like this (JSON representation of the data):
```
{
  "country_code": "+49"
}
```

## Order collection

TBD

## Feedback collection

TBD

## Account collection

TBD

# Access control

TBD