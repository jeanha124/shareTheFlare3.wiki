**Users**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | not null, unique |
| email | string | not null |
| f_name | string | not null, index |
| l_name | string | not null, index |
| display_name | string | not null |
| gender | string | optional: true |
| password_digest | string | not null |           
| session_token | string | not null, unique, index |
| created_at | datetime | not null |
| updated_at  | datetime | not null |

``` 
has_many :photos
has_many :albums
has_many :comments
has_many :tags **bonus**
has_many :favorites **bonus**
```

**Photos**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | not null, unique |
| owner_id | integer | not null |
| title | string | not null |
| description | text | optional: true |          
| created_at | datetime | not null |
| updated_at  | datetime | not null |

``` 
belongs to :owner
belongs to :album
has_one_attached :/picture
has_many :photo_albums
has_many :tags **bonus**
has_many :comments
has_many :favorites **bonus**
```

                                               
**Albums**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | not null, unique |
| owner_id | integer | not null |
| title | string | not null |
| description | text | optional: true |
| created_at | datetime | not null |
| updated_at  | datetime | not null |


``` 
belongs to :owner
has_many :photo_albums
has_many :photos

```

**PhotoAlbums** [Joins Table]

| Column Name | Data Type | Other |
| :----------:| :-------: | :----:|
| id | integer | p-key not null, unique |
| photo_id | integer | f-key not null |
| album_id | integer | f-key not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

``` 
belongs_to :photos
belongs_to :albums
```

**Comments**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | p-key not null, unique |
| commenter_id | integer | f-key not null |
| photo_id | integer | f-key not null |
| body | text | not null |         
| created_at | datetime | not null |
| updated_at  | datetime | not null |

``` 
belongs_to :commenter
belongs_to :photo

```


##Bonus##



**Tags**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | p-key not null, unique |
| title | string | not null |
| author_id | integer | f-key not null |
| photo_id | integer | f-key not null |
| tagee_id | integer | f-key optional: true |       
| created_at | datetime | not null |
| updated_at  | datetime | not null |

``` 
belongs_to :author
belongs_to :photo
belongs_to :tag
has_many :tags

```




**Favorites**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | p-key not null, unique |
| owner_id | integer | f-key not null |
| photo_id | integer | f-key not null |
| created_at | datetime | not null |
| updated_at  | datetime | not null |
``` 
belongs_to :owner
belongs_to :photo

```





**Follows**

| Column Name | Data Type | Other |
| :-------------:| :----------:| :----: |
| id | integer | p-key not null, unique |
| follower_id | integer | f-key not null |
| following_id | integer | f-key not null |
| created_at | datetime | not null |
| updated_at  | datetime | not null |

``` 
belongs_to :follower
belongs_to :following
has_many :followers
has_many :followings

```         