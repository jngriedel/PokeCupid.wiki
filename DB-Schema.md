![image](https://user-images.githubusercontent.com/19957902/180043953-44c7d9ef-9626-4e30-ada6-eeda2bd3ac26.png)

## Pokemon
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| name      | VARCHAR      |   Not Null  |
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
| bio      | VARCHAR      |   Not Null  |
| hashedPassword      | VARCHAR      |   Not Null  |
| pokemonId      | VARCHAR      |   Not Null  |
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



