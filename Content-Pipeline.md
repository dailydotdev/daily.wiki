![Content pipeline diagram](https://raw.githubusercontent.com/dailydotdev/daily/master/assets/architecture/content_pipeline.png)

Daily Content Pipeline is the journey of an article from the moment it's published to the moment it's available on the feed.

It starts by constantly polling hundreds of RSS feeds.
We have two solutions for this, the primary one is Superfeedr.
A SaaS for monitoring the activity of RSS feeds. For every new article it detects, it sends a message to our webhook.

The second solution is currently in beta and we're rolling it out slowly. It's our very own solution for RSS bots.
We had to build our solution as we don't have enough control over Superfeedr. Features like status code monitoring and custom polling interval are not available when using Superfeedr. Also, Superfeedr sometimes has problems with some RSS feeds.

The communication between the services is done asynchronously using Google Pub/Sub.
The services are completely unaware of each other.
Pub/Sub also takes care of resending messages in case of an unexpected failure.

Once the article was detected by the bots, it's scraped, by the crawler (bad naming 😂), to enrich the information we get from the RSS.
Data such as tags, read time, author Twitter handle, cover image, and many more features of the article.

The imager service uploads the cover image to Cloudinary to make sure we can deliver it super fast.
It also creates a low-resolution version of the image and converts it to base 64 to be used as a placeholder. 
This allows us to display immediately a low-resolution image and fade to the full-resolution image when it's ready.

Lastly, when everything's ready, the article with all its new information received by the API and saved to the database.
From there, the article will be available to all the relevant users 🚀