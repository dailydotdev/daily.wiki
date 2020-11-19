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

# Architecture Decision Record

Architecture Decision Record (ADR) documents important decisions that we made along the way.
Every architectural decision makes daily.dev platform what it is for good and for bad.
These ADRs will help us remember why we made the decision and hopefully will help others to make their decisions as well.

Here's a great article to inspire and explain more about ADR:
https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

We use this template to write our ADRs:
https://github.com/joelparkerhenderson/architecture_decision_record/blob/master/adr_template_madr.md

Our ADRs will be managed in a Git repository as I think it will make it much easier to manage compared to a wiki.
All ADRs can be found here:
https://github.com/dailydotdev/daily/blob/master/arch

# Real-time Updates Architecture

![Real-time architecture diagram](https://github.com/dailydotdev/daily/raw/master/assets/architecture/real-time.svg)

Implementing real-time updates is operational heavy. Usually, it's build using WebSocket. It's a technology for bidirectional communication.
WebSocket clusters are very hard to scale because of the state they share with the client, and it's also memory and CPU intensive.
Another thing is that WebSocket servers should receive all the relevant events so they can update the clients.
A Pub/Sub platform with fanout support is needed to achieve this condition, otherwise, some clients might not receive the updates.

Our event-driven architecture is heavily based on Google Pub/Sub solution which, unfortunately, doesn't support fanout out-of-the-box.
The background processor listens to the relevant Pub/Sub events and publishes them to Redis which then sends them to all the WebSocket servers.

This architecture is very flexible and was easy to implement.

These are the relevant ADRs, for further reading:
* [ADR 2: GraphQL Pub/Sub Implementation](https://github.com/dailydotdev/daily/blob/master/arch/adr-002-gql-pubsub-impl.md)
* [ADR 3: WebSocket Infrastructure](https://github.com/dailydotdev/daily/blob/master/arch/adr-003-websocket-infra)