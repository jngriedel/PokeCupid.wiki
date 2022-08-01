![image](https://user-images.githubusercontent.com/19957902/182054684-a4387633-5c58-44e3-85a7-be92f9e18ce6.png)

## Users
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| username      | VARCHAR      |   Unique, Not Null  |
| name      | VARCHAR      |   Not Null  |
| bio     | VARCHAR      |   Not Null  |
| profileImg    | VARCHAR    |    |
| email      | VARCHAR      |   Unique, Not Null  |
| hashed_password    | VARCHAR      |   Not Null  |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |


## Mutuals
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id           | integer       | PK, Not Null |
| userId1      | integer      |   Not Null  |
| userId2      | integer      |   Not Null  |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |

## Creets
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| userId      | VARCHAR      |   Not Null  |
| imageUrl     | VARCHAR      |  |
| content      | VARCHAR      |   Not Null |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |

## Comments
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| userId      | VARCHAR      |   Not Null  |
| creetId      | int      |   Not Null  |
| content      | VARCHAR      |   Not Null |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |

## Messages
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| content      | VARCHAR      |   Not Null  |
| userId      | integer      |   Not Null  |
| matchId      | integer      |   Not Null  |
| createdAt    | timestamp      |   Not Null  |




