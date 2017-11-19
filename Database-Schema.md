Database Schema
======

`users`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `img_url` | string | |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* has_many :boards
* has_many :comments
* has_many :shared_boards // through: board_shares // source: shared_boards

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

* `author_id` references `users`
* has_many :lists

* belongs to :user

`board_shares`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `board_id` | integer | not null, indexed, foreign key |
| `contributor_id` | integer | not, null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `contributor_id` references `users`

`lists`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `board_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* has_many :cards

* belongs_to :board

`cards`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `list_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `due_date` | datetime | |
| `description` | text | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* _design right now doesn't have descriptions on cards but I figured add it in, better to have as an option than not?_

* has many :comments

* belongs to :list

`comments`
------
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `card_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* belongs to :user
* belongs to :card 