### Users
- user_id (PK)
- name

### Videos
- video_id (PK)
- name
- category
- likes
- reg_date
- URL (임시, 스트리밍 공부 후 수정 필요)

### MyLists
- mylist_id (PK)
- user_id (FK references Users)
- video_id (FK references Videos)

### Likes
- like_id (PK)
- user_id (FK references Users)
- video_id (FK references Videos)

### Tags
- tag_id (PK)
- video_id (FK references Videos)
- name

![](https://i.imgur.com/WzcMssb.png)