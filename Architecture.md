# Overview

![Overview architecture diagram](https://github.com/dailydotdev/daily/raw/master/assets/architecture/overview.svg)

Like every architecture, daily's architecture is split into layers.

The users usually interact with the leftmost layer which consists of the applications, the extension, and the webapp.

The data to these applications is delivered by the third layer. The services in this layer expose a front-facing API. 
The two main APIs are the Daily API which delivers the articles, feeds, and engagement layer. And the Gateway is in charge of user management, authentication, referrals, and exposing some internal APIs of the microservices layer to the public when needed. We use both GraphQL and REST, depending on the use case.

To balance the load and throttle potential DDoS attacks, we use Google Cloud Load Balancer as a gateway to all public requests.

Finally, the microservices layer consists of several web services, event processor, and scheduled jobs.
The web services are exposed through the aforementioned Gateway.
The event processors react to Google Cloud Pub/Sub messages and can be used to send emails, update reputation, share denormalized data between services, and more.
We use Kubernetes cron job to schedule certain scripts to run in fixed time slots.