# Users
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| f_name | string | not null |
| l_name | string | not null |
| email | string | not null, indexed, unique |
| location | point |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true


# Listings
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| description | text | not null |
| location | integer | not null |
| price | integer | not null |
| capacity | integer | not null |

# Bookings
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| guest_id | integer | not null |
| listing_id | integer |not null |
| check_in | datetime | not null | 
| check_out | datetime |not null |

# Amenities/Activities/Listings Join
| column name | data type | details |
| --- | --- | --- |
| listing_id| integer |  |
| amenity_id | integer |  |
| activity_id | integer |  |

# Amenities
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| showers | boolean | not null |
| toilets | boolean | not null |
| parking | boolean | not null |
| wifi | boolean | not null |
| pets | boolean | not null |

# Activities
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| fishing | boolean | not null |
| hiking | boolean | not null |
| swimming | boolean | not null |
| campfire | boolean | not null |
| stargazing | boolean | not null |

# Reviews
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| author_id | integer | not null |
| listing_id | integer | not null |
| title| string| not null|
| body | text | not null|

# Photos
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| url | string | not null |
| listing_id | integer | not null |
