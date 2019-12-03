# Users
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| f_name | string | not null |
| l_name | string | not null |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |

# Bookings
| column name | data type | details |
| --- | --- | --- |

# Amenities
| column name | data type | details |
| --- | --- | --- |

# Reviews
| column name | data type | details |
| --- | --- | --- |