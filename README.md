# LLD: Stack Overflow

## 1. Problem Statement

Design a simplified version of Stack Overflow where users can:

1. Register/Login
2. Ask questions
3. Answer questions
4. Comment on posts
5. Upvote/Downvote
6. Add tags
7. Search questions
8. Earn reputation
9. Accept answers
10. View feeds

The system should be:

1. Modular
2. Extensible
3. Scalable
4. Easy to maintain

## 2. Functional Requirements

## Core Features

1. User Authentication
2. Ask Question
3. Edit/Delete Question
4. Post Answer
5. Comment on Question/Answer
6. Voting System
7. Reputation System
8. Tagging
9. Search Questions
10. Accept Answer
11. Notification System

## 3. Non Functional Requirements

## Scalability

1. Millions of questions
2. Millions of concurrent users

## Availability

1. Read-heavy platform
2. High uptime

## Performance

1. Fast search
2. Fast feed loading

## Maintainability

1. Clean layered architecture
2. SOLID principles

## 4. Core Entities

## User

```
classUser {
Longid;
Stringusername;
Stringemail;
StringpasswordHash;
intreputation;
UserStatusstatus;
}
```

## Question

```
classQuestion {
Longid;
Stringtitle;
Stringcontent;
Userauthor;
List<Tag>tags;
List<Answer>answers;
List<Comment>comments;
VoteCountvotes;
QuestionStatusstatus;
LocalDateTimecreatedAt;
}
```

## Answer

```
classAnswer {
Longid;
Stringcontent;
Userauthor;
Questionquestion;
List<Comment>comments;
VoteCountvotes;
booleanaccepted;
LocalDateTimecreatedAt;
}
```

## Comment

```
classComment {
Longid;
Stringcontent;
Userauthor;
LocalDateTimecreatedAt;
}
```

## Tag

```
classTag {
Longid;
Stringname;
Stringdescription;
}
```

## Vote

```
classVote {
Longid;
Uservoter;
VoteTypetype;
}
```

## 5. Enum Classes

```
enumVoteType {
UPVOTE,
DOWNVOTE
}
```

```
enumUserStatus {
ACTIVE,
BLOCKED,
DELETED
}
```

```
enumQuestionStatus {
OPEN,
CLOSED,
DELETED
}
```

## 6. Relationships

## User Relationships

1. One user can ask many questions
2. One user can answer many questions
3. One user can comment many times
4. One user can vote many times

## Question Relationships

1. One question has many answers
2. One question has many comments
3. One question has many tags

## Answer Relationships

1. One answer belongs to one question
2. One answer has many comments

## 7. Class Diagram

![image.png](image.png)

## 8. Design Patterns Used

### 1. Factory Pattern

Used for creating posts.

```
interfacePostFactory {
PostcreatePost();
}
```

### Reason:

1. Avoid object creation complexity
2. Easy extension

### 2. Strategy Pattern

Used for ranking algorithms.

```
interfaceRankingStrategy {
List<Question>rank(List<Question>questions);
}
```

### Different Strategies

1. Newest First
2. Most Voted
3. Trending

### 3. Observer Pattern

Used for notifications.

```
interfaceObserver {
voidupdate(Notificationnotification);
}
```

### Examples

1. New answer notification
2. Comment notification
3. Mention notification

### 4. Singleton Pattern

Used for cache manager.

```
classCacheManager {
privatestaticCacheManagerinstance;
}
```

## 9. Service Layer Design

### User Service

```
interfaceUserService {

Userregister(RegisterRequestrequest);

Userlogin(LoginRequestrequest);

voidupdateProfile(Useruser);
}
```

### Question Service

```
interfaceQuestionService {

QuestionaskQuestion(AskQuestionRequestrequest);

QuestiongetQuestion(LongquestionId);

List<Question>search(Stringkeyword);

voiddeleteQuestion(Longid);
}
```

### Answer Service

```
interfaceAnswerService {

AnswerpostAnswer(PostAnswerRequestrequest);

voidacceptAnswer(LonganswerId);
}
```

### Vote Service

```
interfaceVoteService {

voidvoteQuestion(LonguserId,
LongquestionId,
VoteTypetype);

voidvoteAnswer(LonguserId,
LonganswerId,
VoteTypetype);
}
```

## 10. Repository Layer

### Question Repository

```
interfaceQuestionRepository {

Questionsave(Questionquestion);

Optional<Question>findById(Longid);

List<Question>searchByKeyword(Stringkeyword);
}
```

### Answer Repository

```
interfaceAnswerRepository {

Answersave(Answeranswer);

List<Answer>findByQuestionId(LongquestionId);
}
```

## 11. Database Design

### Users Table

| Column | Type |
| --- | --- |
| id | BIGINT |
| username | VARCHAR |
| email | VARCHAR |
| reputation | INT |

### Questions Table

| Column | Type |
| --- | --- |
| id | BIGINT |
| title | VARCHAR |
| content | TEXT |
| user_id | BIGINT |
| created_at | TIMESTAMP |

### Answers Table

| Column | Type |
| --- | --- |
| id | BIGINT |
| question_id | BIGINT |
| user_id | BIGINT |
| content | TEXT |
| accepted | BOOLEAN |

### Tags Table

| Column | Type |
| --- | --- |
| id | BIGINT |
| name | VARCHAR |

### Question Tags Table

| Column | Type |
| --- | --- |
| question_id | BIGINT |
| tag_id | BIGINT |

### Votes Table

| Column | Type |
| --- | --- |
| id | BIGINT |
| user_id | BIGINT |
| post_id | BIGINT |
| vote_type | VARCHAR |

## 12. Use Case Diagram

![image.png](diagrams/image%201.png)

## 13. Sequence Diagrams

![image.png](diagrams/image%202.png)

## 14. Component Diagram

![image.png](diagrams/image%203.png)

## 15. Deployment Diagram

![image.png](diagrams/image%204.png)

## 16. Activity Diagram

![image.png](diagrams/image%205.png)
