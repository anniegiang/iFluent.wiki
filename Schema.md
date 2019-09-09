## `users`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:|                    
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |     
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |  

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`           

## `lessons`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:|  
| `id`              | integer       | not null, primary key     |
| `teacher_id`      | integer       | not null, indexed         |

* `teacher_id` references users
* index on `teacher_id`

## `lesson enrollments`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `id`              | integer       | not null, primary key     |
| `student_id`      | integer       | not null, indexed         |
| `lesson_id`       | integer       | not null, indexed         |

* `student_id` references users
* `lesson_id` references lessons
* index on `student_id`
* index on `lesson_id`

## `reviews`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `id`              | integer       | not null, primary key     |
| `student_id`      | integer       | not null, indexed         |
| `lesson_id`       | integer       | not null, indexed         |
| `body`            | text          | not null                  |

* `student_id` references users
* `lesson_id` references lessons
* index on `student_id`
* index on `lesson_id`

## `teacher availability`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `id`              | integer       | not null, primary key     |
| `teacher_id`      | integer       | not null, indexed         |
| `availability`    | datetime      | not null                  |

* `teacher_id` references users
* index on `teacher_id`

## `teacher details`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `id`              | integer       | not null, primary key     |
| `teacher_id`      | integer       | not null, indexed         |
| `country`         | string        | not null                  |
| `about_me`        | text          | not null                  |
| `title`           | string        | not null                  |
| `availability`    | datetime      | not null                  |
| `video_url`       | string        |                           |
| `picture_url`     | string        |                           |
| `hourly_rate`     | integer       |                           |
| `trial_rate`      | integer       |                           |
| `work_experience` | string        |                           |
| `education`       | string        |                           |
| `certificates`    | string        |                           |

* `teacher_id` references users
* index on `teacher_id`

## `lesson details`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `id`              | integer       | not null, primary key     |
| `lesson_id`       | integer       | not null, indexed         |
| `title`           | string        | not null                  |
| `description`     | text          | not null                  |
| `category`        | text          | not null                  |
| `language_id`     | integer       | not null                  |
| `price`           | integer       | not null                  |
| `duration`        | integer       | not null                  |

* `lesson_id` references lessons
* `language_id` references languages
* index on `lesson_id`

## `languages`
| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `language`        | string        | not null                  |
| `lesson_id`       | integer       | not null                  |

* `lesson_id` references lessons

## `teacher teaches`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `teacher_id`      | integer       | not null                  |
| `language_id`     | integer       | not null                  |
| `fluency`         | integer       | not null                  |

* `teacher_id` references users
* `language_id` references languages

## `teacher speaks`

| **column name**   | **data type** | **details**               |
| ------------------|:-------------:| -------------------------:| 
| `teacher_id`      | integer       | not null                  |
| `language_id`     | integer       | not null                  |
| `fluency`         | integer       | not null                  |

* `teacher_id` references users
* `language_id` references languages



