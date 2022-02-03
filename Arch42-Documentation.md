# Introduction
We are making an API server which will store multi-tenant data for mailing lists and use google apis to mail our followers.

# Contraints
- Database we will be using is MongoDB (shout out to Dave)
- We want to deploy to Google Cloud Engine or another GCP service
- We want to keep costs minimal and only run servers when we have to
- We will be using the programming language Go

# Scopes & Context
We will be integrating with gmail via the Google (documentation: https://developers.google.com/gmail/api/quickstart/go)

# Solution Strategy
We are going to use a basic server-client architecture. The server will be compose of an http handler validating requests and delegating actions to a database client pool and a gmail adapter client.

# Building Blocks View

![UML Diagram ](https://cdn.discordapp.com/attachments/860735170893709312/938685347066425414/MailEm_UML.png)


