To decouple services as much as possible, we minimize direct communication between them.
Instead, each service can broadcast events using Google Pub/Sub and every service can subscribe to any event and react to it.
This is perfect for data denormalization, background jobs, etc.

Every Pub/Sub message is a combination of a topic (event name) and payload.


| Topic | Description | Publisher |
| --- | --- | --- |
| pub-request | Fired when a new source (publication) is requested | daily-api
| post-upvoted | Fired when a post is upvoted | daily-api
| post-upvote-canceled | Fired when an existing post upvoted is canceled | daily-api
| comment-upvoted | Fired when a comment is upvoted | daily-api
| post-commented | Fired when a post is commented, this means only main comments without replies | daily-api
| comment-commented | Fired when a comment is commented, this means only replies | daily-api
| comment-featured | Fired when a comment is selected to be featured | daily-api
| user-reputation-updated | Fired when a user's reputation is increased or decreased | daily-api
| comment-upvote-canceled | Fired when an existing comment upvote is canceled | daily-api
| post-author-matched | Fired when the author of a post is daily.dev's user | daily-api
| send-analytics-report | Fired when it's time to send an analytics report to the user | daily-api
| user-registered | Fired when a new user is registered for the first time | daily-gateway
| user-updated | Fired when a user updated their profile | daily-gateway