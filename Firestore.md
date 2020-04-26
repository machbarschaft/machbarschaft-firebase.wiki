We use the Firebase Cloud Firestore as the central element in our architecture to save processed data from Twilio and make it accessible to the Android and iOS apps.

# Data structure

Most of the data stored is linked to the locale (country) that it was generated in. Thus we separate the data in different locale based collections. Within each of the locale based collections the structure of the data is the same.

As a general naming scheme for all collections, documents and fields we use the all_lower_case scheme where multiple words are separated by an underscore.

Each of the collections in our Firestore database has its own section below explaining its content. The structure of each document within a collection is defined by naming the key of a field, as well as its type and an explanation of how to interpret the contents of the field. Since a NoSQL database does not enforce the structure of its data, all clients working with the database must ensure that they stick to the structures defined below.

* [Locale collection](Firestore-Collection-Locale)
  * [Order collection](Firestore-Collection-Order)
    * [Log collection](Firestore-Collection-Log)
  * [Feedback collection](Firestore-Collection-Feedback)
* [Account collection](Firestore-Collection-Account)

# Access control

TBD
