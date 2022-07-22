![image](https://user-images.githubusercontent.com/19957902/180468582-9c086323-21a3-440c-828a-4d683da01f08.png)

## Pokemon
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| name      | VARCHAR      |   Not Null  |
| imgUrl      | VARCHAR      |   Not Null  |
| type      | VARCHAR      |   Not Null  |
| personality      | VARCHAR      |   Not Null  |

## Answers
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| content      | VARCHAR      |   Not Null  |
| userId      | integer      |   Not Null  |
| questionId      | integer      |   Not Null  |

## Users
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| name      | VARCHAR      |   Not Null  |
| email      | VARCHAR      |   Not Null, Unique |
| gender      | VARCHAR      |   Not Null |
| bio      | VARCHAR      |   Not Null  |
| hashedPassword      | VARCHAR      |   Not Null  |
| pokemonId      | integer     |   Not Null  |
| created_at      | timestamp      |   Not Null  |

## Profile Images
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| imgUrl      | VARCHAR      |   Not Null  |
| title      | VARCHAR      |   Not Null  |
| userId      | integer      |   Not Null  |

## Matches
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| userId      | integer      |   Not Null  |
| userId2      | integer      |   Not Null  |

## Messages
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| content      | VARCHAR      |   Not Null  |
| userId      | integer      |   Not Null  |
| matchId      | integer      |   Not Null  |



