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

The `order` collection stores the orders that have been made via our Twilio bot. It is a sub-collection of a locale document.

### Document structure

TBD

### Example

An example document could look like this (JSON representation of the data):
```
{
  "type": "groceries",
  "urgency": "today",
  "name": "Jane Doe",
  "phone_number": "+49123456789",
  "address": {
    "street": "Adalbertstraße",
    "house_number": "5a",
    "zip": "36039",
    "city": "Fulda"
  },
  "location": {
    "gps": [50.55856° N, 9.676204° E],
    "geohash": "u0yzs5vuzys"
  },
  "extras": {
    "car_necessary": true,
    "prescription": false
  },
  "status": "in_progress",
  "account_id": "abcdefghi",
  "log": [
    {
      "timestamp": 2020-04-01 14:23:44,
      "account_id": "twilio",
      "message": "created"
    }, {
      "timestamp": 2020-04-01 15:19:21,
      "account_id": "abcdefghi",
      "message": "assigned"
    }
  ]
}
```

## Feedback collection

TBD

### Document structure

TBD

### Example

TBD

## Account collection

TBD

### Document structure

TBD

### Example

TBD

# Access control

TBD