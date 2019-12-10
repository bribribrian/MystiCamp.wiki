# Users
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| f_name | string | not null |
| l_name | string | not null |
| email | string | not null, indexed, unique |
| lat | float |
| lng | float |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true


# Listings
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| host_id | integer | not null |
| lat | float | not null |
| lng | float | not null |
| state | string | not null |
| area | string | not null |
| price | integer | not null |
| capacity | integer | not null |
| minimum stay | integer | not null |
| elevation| integer | not null|
| temperature | integer | not null |
| distance | integer | not null |
| rating | float | not null |


# Bookings
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| guest_id | integer | not null |
| listing_id | integer |not null |
| num_guests | integer |not null |
| check_in | datetime | not null | 
| check_out | datetime |not null |

# Amenities/Activities/Essentials/Listings Join
| column name | data type | details |
| --- | --- | --- |
| listing_id| integer |  |
| amenity_id | integer |  |
| activity_id | integer |  |
| essential_is | integer |  |

# Essentials
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| type | string | not null |

# Amenities
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| type | string| not null |

# Activities
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| type | string | not null |

# Terrain
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| type | string | not null |

# Lodging
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| lodging type | string | not null |
| number_sites | integer | not null |
| max_guests | integer | not null |
| accessibility | string | not null |
| ada_access | boolean |not null

# Reviews
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| author_id | integer | not null |
| listing_id | integer | not null |
| title| string| not null |
| body | text | not null |
| recommended | boolean | not null |

# Photos
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| url | string | not null |
| listing_id | integer | not null |
