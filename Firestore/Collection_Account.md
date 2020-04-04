## Account collection

|     |     |
| --- | --- |
| Name | `account` |
| Context | database root |
| Document IDs | user ids |

The account collection stores additional information about a user, as well as some user settings that should be retiained even between devices. The names of the documents are the user ids of the accounts from Firebase Auth.

### Document structure

As there are currently no additional information, nor any user settings, these documents have no fields yet.

### Example

An example document `/account/abcdefghi6KLmn0pqrst` could look like this (JSON representation of the data):
```
{

}
```
