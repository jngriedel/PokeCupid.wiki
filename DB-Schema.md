![image](https://user-images.githubusercontent.com/19957902/182054684-a4387633-5c58-44e3-85a7-be92f9e18ce6.png)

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
| title      | VARCHAR      |     |
| userId      | integer      |   Not Null  |

## Matches
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| userId      | integer      |   Not Null  |
| userId2      | integer      |   Not Null  |
| matched      | boolean      |     |
| createdAt      | timestamp     |  Not Null   |
| matchTime     | timestamp     |     |

## Messages
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| content      | VARCHAR      |   Not Null  |
| userId      | integer      |   Not Null  |
| matchId      | integer      |   Not Null  |
| createdAt    | timestamp      |   Not Null  |




