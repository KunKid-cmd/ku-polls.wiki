# KU Polls Project Domain Model

<img width="711" alt="ภาพถ่ายหน้าจอ 2566-09-18 เวลา 09 05 02" src="https://github.com/KunKid-cmd/ku-polls/assets/115053938/421239b9-dc6d-44dd-a625-89ddd1641f39">

## Description
1) `User` - A voter who can submit vote, contains username, and password for authentication.

2) `Vote` - A vote made by a voter, contains the user who vote, and their selected choice.

3) `Choice` - A choice from a question, contains the text of that choice.

4) `Question` - A poll question, contains the text of that question.

## Relationships

- A `Vote` is voted by a User. A Vote has only one User, but a User can have multiple Vote.

- A `Choice` is selected by a Vote. A Vote has only one Choice that is selected by a User.

- A `Question` contains multiple Choice.