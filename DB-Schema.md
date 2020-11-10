# Users Table
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| Id              | Integer   | Not Null                  |
| Username        | String    | Not Null, Indexed, Unique |
| Email           | String    | Not Null, Indexed, Unique |
| Password Digest | String    | Not Null                  |
| Session Token   | String    | Not Null, Unique          |
| Created At      | Datetime  | Not Null                  |
| Updated At      | Datetime  | Not null                  |

Index on Username 

Index on Email 

# Videos Table
| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| Id          | Integer   | Not Null          |
| Title       | String    | Not Null, Indexed |
| Time        | Datetime  | Not Null          |

Index on Title 

# Genres Table
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| Id          | Integer   | Not Null         |
| Genre       | String    | Not Null, Unique |

# Genre Video Joins Tables 


| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| Id          | Integer   | Not Null         |
| Video Id    | Integer   | Not Null, Unique |
| Genre Id    | Integer   | Not Null, Unique |

Video Id references Videos

Genre Id references Genres


# MyList Table

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| Id          | Integer   | Not Null              |
| User Id     | Integer   | Not Null, Foreign Key |

User Id references Users



# MyList Videos Joins Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| Id          | Integer   | Not Null              |
| My List Id  | Integer   | Not Null, Foreign Key |
| Video Id    | Integer   | Not Null, Foreign Key |

