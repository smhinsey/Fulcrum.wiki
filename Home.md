# Fulcrum

## Goals

If you compare two web applications with different feature sets, they will still have a lot of common code. Business related concepts such as user accounts, security groups, permissions often overlap, but there is also a lot of common code to handle the basic mechanics of the app, such as the front end UI talking to the back end API, validation, and authorization. It's this latter category of infrastructure duplication that Fulcrum core aims to address, while the Fulcrum seed project provides a default set of common business concepts.

Rather than functioning as an over-arching framework which touches all aspects of the system's design and implementation, such as Ruby on Rails or the other frameworks it inspired, Fulcrum's goal is to act as a glue library which makes it easy for a back end developer to expose a consistent and easy to consume API for the front end developer. 

## What It Isn't

Although the seed project lays out some general blueprints, it's not the goal or intention of Fulcrum to dictate the specific architecture of either the web UI or the server-side system. In this sense, it can be seen to act as something like an anti-corruption layer (DDD) or service facade (PEAA) between the internal architecture of your server and of your client app, allowing each to be designed in the manner most appropriate to its circumstances.

## Commands & Handlers

For every feature in an application which involves modifying it's state, or data, there is a corresponding command which encapsulates that modification and captures validation information, such as required fields, value ranges, and so on. These commands are represented as C# classes and validation is applied by using the System.Data.Annotations attributes.  Commands do not return values directly, but each command has a corresponding publication record which tracks its progress, and command handlers can associate a reference to a query along with a set of parameters with these records, allowing the UI to publish a command, poll for its completion, and then execute the supplied queries to see the command's effect.

Command handlers can designed one-per-class or they can be grouped logically into classes. Currently, more than one handler can be registered for a given command and they will be processed in serial, in a non-deterministic order. This is subject to change in future releases. Command handlers interact with the core of the system. For example, a command handler might pass some of its parameters to one domain service call and the other parameters to a second service. Another app might have command handlers which interact with aggregate roots. Handlers are similar to controllers in the MVC pattern in that they serve primarily as intermediaries between the UI and the core system, providing the developer an opportunity to transform inbound parameters, obtain additional data where necessary, and perform any required validation prior to invoking the core system.

## Queries

As commands modify the application's state, queries return it. A query consists of a C# class with one or more public method with one or more parameters. Similarly to command handlers, Fulcrum doesn't mandate any particular implementation approach for the queries themselves. They can use Entity Framework, Dapper, neo4j, redis, or anything for which a C# provider can be found.

## Command API

## Query API

## Command Service (Javscript)

## Query Service (Javascript)

## Roadmap