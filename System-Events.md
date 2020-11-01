To decouple services as much as possible, we minimize direct communication between them.
Instead, each service can broadcast events using Google Pub/Sub and every service can subscribe to any event and react to it.
This is perfect for data denormalization, background jobs, etc.

Every Pub/Sub message is a combination of a topic (event name) and payload.


| Topic | Description | Publisher |
| --- | --- | --- |
| ad-image-processed | Fired when an ad image was uploaded to the cloud | imager (daily-functions) 
| comment-commented | Fired when a comment is commented, this means only replies | daily-api
| comment-featured | Fired when a comment is selected to be featured | daily-api
| comment-upvote-canceled | Fired when an existing comment upvote is canceled | daily-api
| comment-upvoted | Fired when a comment is upvoted | daily-api
| crawled-post | Fired when a new post is scraped | crawler (daily-functions)
| find-segment | Fired by a Cron job to start a segmentation process | daily-api
| post-author-matched | Fired when the author of a post is daily.dev's user | daily-api
| post-commented | Fired when a post is commented, this means only main comments without replies | daily-api
| post-fetched | Fired when a new post is discovered by the RSS bots | webhook (daily-functions) / daily-api
| post-image-processed | Fired when a post cover image was uploaded to the cloud | imager (daily-functions) 
| post-upvote-canceled | Fired when an existing post upvoted is canceled | daily-api
| post-upvoted | Fired when a post is upvoted | daily-api
| post-reached-views-threshold | Fired when a post reaches a certain views threshold | daily-api
| pub-request | Fired when a new source (publication) is requested | daily-api
| segment-found | Fired when a user was segmented | daily-api
| send-analytics-report | Fired when it's time to send an analytics report to the user | daily-api
| user-registered | Fired when a new user is registered for the first time | daily-gateway
| user-reputation-updated | Fired when a user's reputation is increased or decreased | daily-api
| user-updated | Fired when a user updated their profile | daily-gateway
| views | Fired by a Cron job to start views and ranking process | daily-api