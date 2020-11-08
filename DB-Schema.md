Users# 
Column Name	Data Type	Details
id	integer	not null
username	string	not null, indexed, unique
email	string	not null, unique, indexed
password_digest	string	not null
session_token	string	not null, unique
created_at	datetime	not null
updated_at	datetime	not null 
Index on username 
Index on email

Videos
Column Name	Data Type	Details
id	integer	not null 
Title	string	not null, indexed
Time	datetime	not null
Index on Title

Genres
Column Name	Data Type	Details
Id	Integer	Not null
Genre	String	Not null, unique

Genre/Video Joins Table
Column Name	Data Type	Details
Id	Integer	Not null
video_id 	Integer	Not null, foreign key
Genre_id	Integer	Not null, foreign ke

Video Id references Videos
Genre Id references Genres
