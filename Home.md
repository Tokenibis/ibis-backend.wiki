Welcome to the ibis-backend wiki! The Ibis Backend is a django-powered api that exposes access to the authoritative Token Ibis database. At the moment, it only interfaces with the official Token Ibis frontend app, but our intent is to keep it as flexible as possible so that it can eventually be used by alternative front-end apps, web dashboards, data analysis applications, etc.

## Authentication

Authentication is obtained via Oauth through Google, Facebook, and eventually twitter. No standalone authentication is allowed except for administrative roles. Currently, the process uses the more secure code authentication process, but we might switch to implicit token authentication for simplicity and flexibility.

The current logic for authentication is largely derived from the following two guides:

https://wsvincent.com/django-allauth-tutorial-custom-user-model/
https://gist.github.com/dgilge/dbe9260208aadee535cef7c412a1162e

## Stack

The important components of the stack are:
- Database - Currently, we are using the default sqlite database for developing, but we will eventually switch to postgresql or mysql. This change should not affect development whatsoever.
- Django - The base Django layer contains logic for accessing the underlying database.
- Django Rest Framework - DRF serializes the data model into JSON objects. However, we do NOT provide a REST API. Instead, we use...
- Graphene - Graphene is a GraphQL server library that integrates well with DRF. This library lets us define the GraphQL schema that eventually gets served to the client application at https://tokenibis.org/graphql.

## Architecture

Currently, the code is broken down into two "applications"

### User

The Ibis-agnostic user logic is contained in a seperate application. In the future, it is conceivable that we might have weird non-Ibis auxillary applications that still need this basic user info. In any case, the consensus is that this is good practice in general. The User model contains information like username, when the account was first created, last login, and all authentication information.

### Ibis

This is the main application that contains all information and logic related to the actual Ibis app. The most important point here is that it "hooks on to" the User application through the ibis.IbisUser model, which has a one-to-one primary key mapping with user.User. Thus, IbisUser is roughly and instance of User that the other Ibis models can reference without having to go outside the application.

## Database

An automatically-generated visualization of the full Django model is show below

![image](https://user-images.githubusercontent.com/26100246/56867195-e25d6980-699f-11e9-8cc7-f0f1461901b8.png)