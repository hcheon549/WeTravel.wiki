# Schema

## `Users`
| Column Name   | Data Type | Detail |
| ------------- | --------- | ------ |
| `id` | Integer | Primary Key |
| `Username` | String | Not Null, Unique, Index |
| `Password_Digest` | String | Not Null |
| `Session_Token` | String | Not Null, Index |
| `fname` | String | Not Null |
| `lname` | String | Not Null |
| `Introduction` | Text | Not Null |
| `Profile_pic` | String | Not Null |
| `Location_id` | Integer | Not Null, Foreign Key |
| `Created_at` | Datetime | Not Null |
| `Updated_at` | Datetime | Not Null |


## `Listings`
| Column Name   | Data Type | Detail |
| ------------- | --------- | ------ |
| `id` | Integer | Primary Key |
| `Host_id` | Integer | Not Null, Foreign Key, Index |
| `Location_id` | Integer | Not Null, Foreign Key, Index |
| `Title` | String | Not Null |
| `Type` | String | Not Null(Entire house/shared room) |
| `Num_guest` | Integer | Not Null |
| `Num_bedroom` | Integer | Not Null |
| `Num_bed` | Integer | Not Null |
| `Price` | Float | Not Null |
| `Description` | Text | Not Null |
| `Amenities` | Array | Not Null |
| `Pictures` | Array | Not Null |
| `Created_at` | Datetime | Not Null |
| `Updated_at` | Datetime | Not Null |

## `Rentals`
| Column Name   | Data Type | Detail |
| ------------- | --------- | ------ |
| `id` | Integer | Primary Key |
| `Renter_id` | Integer | Not Null, Foreign Key, Index |
| `Listing_id` | Integer | Not Null, Foreign Key, Index |
| `Start_date` | Date | Not Null |
| `End_date` | Date | Not Null |
| `Num_Guest` | Integer | Not Null |
| `Created_at` | Datetime | Not Null |
| `Updated_at` | Datetime | Not Null |

## `Reviews`
| Column Name   | Data Type | Detail |
| ------------- | --------- | ------ |
| `id` | Integer | Primary Key |
| `Author_id` | Integer | Not Null, Foreign Key, Index |
| `Listing_id` | Integer | Not Null, Foreign Key, Index |
| `Body` | Text | Not Null |
| `Rating` | Integer | Not Null |

## `Locations`
| Column Name   | Data Type | Detail |
| ------------- | --------- | ------ |
| `id` | Integer | Primary Key, Index |
| `City` | String | Not Null |
| `State` | String | Not Null |