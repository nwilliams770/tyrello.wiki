Database Schema
======

`users`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`boards`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null | 
| `author_id` | integer | not null, indexed, foreign key |
| `starred` | boolean | default: false |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`board_shares`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |

| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`lists`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |

| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`cards`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |

| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`comments`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |

| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |