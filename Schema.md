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
| campfire | boolean | not null |
| toilets | boolean | not null|
| pets | boolean |not null|

# Amenities
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| showers | boolean | not null |
| bins | boolean | not null |
| picnic_tables | boolean | not null |
| wifi | boolean | not null |
| kitchen | boolean | not null |
| potable_water | boolean | not null |


# Activities
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| fishing | boolean | not null |
| hiking | boolean | not null |
| swimming | boolean | not null |
| biking | boolean | not null |
| wildlife_watching | boolean | not null |
| horseback_riding | boolean | not null |
| paddling | boolean | not null |
| climbing | boolean | not null |

# Lodging
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| lodging type | string | not null |
| number_sites | integer | not null |
| max_guests | integer | not null |
| accessibility | string | not null |
| ada_access | boolean |not null

# Vibe
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| elevation | integer | not null |
| temperature | integer | not null |
| distance | integer | not null |

# Terrain

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| forest | boolean | not null |
| lake | boolean | not null |
| mountain | boolean | not null |
| waterfall | boolean | not null |
| swimming_hole | boolean | not null |
| prairie_meadow | boolean | not null |
| river_stream | boolean | not null |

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
