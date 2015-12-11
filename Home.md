# Fulcrum

## Goals

If you compare two web applications with different feature sets, they will still have a lot of common code. Business related concepts such as user accounts, security groups, and permissions often overlap, but there is also a lot of common code to handle the basic mechanics of the app, such as the front end UI talking to the back end API, validation, and authorization. It's this latter category of infrastructure duplication that Fulcrum core aims to address, while the Fulcrum seed project provides a default set of common business concepts.

## What It Isn't

Although the seed project lays out some general blueprints, it's not the goal or intention of Fulcrum to dictate the specific architecture of either the web UI or the server-side system. In this sense, it can be seen to act as something like an anti-corruption layer (DDD) or service facade (PEAA) between the internal architecture of your server and of your client app, allowing each to be designed in the manner most appropriate to its circumstances.

Rather than functioning as an over-arching framework which touches all aspects of the system's design and implementation, such as Ruby on Rails or the other frameworks it inspired, Fulcrum's goal is to act as a glue library which makes it easy for a back end developer to expose a consistent and easy to consume API for the front end developer. 

## High Level

Fulcrum consists of two major pieces: the core system, located in /src, and the seed projects, located in /seed. The core system is designed to be usable without the seed project, although the seed project has been put together as recommended approach, so it should be the first choice. The seed project consists of 4 projects: the web app /auth, which hosts Identity Server 3 and Membership Reboot, which provides oauth bearer tokens, token revocation and refresh services, as well as user claims; the web app /api, which hosts the command and query APIs, along with other generic reusable APIs such as a file upload service; the web app /app, which contains no server-side compiled code, only HTML, Javascript, CSS, images, and other related assets; and the FulcrumSeed class library, which contains infrastructure code for supporting the 3 web projects, configuring Identity Server and Membership Reboot, and also the commands and queries representing a user system which includes user accounts, roles, and claims. 

## Commands & Handlers

For every feature in an application which involves modifying it's state, or data, there is a corresponding command which encapsulates that modification and captures validation information, such as required fields, value ranges, and so on. These commands are represented as C# classes and validation is applied by using the System.Data.Annotations attributes.  Commands do not return values directly, but each command has a corresponding publication record which tracks its progress, and command handlers can associate a reference to a query along with a set of parameters with these records, allowing the UI to publish a command, poll for its completion, and then execute the supplied queries to see the command's effect.

Command handlers can designed one-per-class or they can be grouped logically into classes. Currently, more than one handler can be registered for a given command and they will be processed in serial, in a non-deterministic order. This is subject to change in future releases. Command handlers interact with the core of the system. For example, a command handler might pass some of its parameters to one domain service call and the other parameters to a second service. Another app might have command handlers which interact with aggregate roots. Handlers are similar to controllers in the MVC pattern in that they serve primarily as intermediaries between the UI and the core system, providing the developer an opportunity to transform inbound parameters, obtain additional data where necessary, and perform any required validation prior to invoking the core system.

Commands may be restricted to specific user claims with the use of the RequiresClaim attribute.

## Queries

As commands modify the application's state, queries return it. A query consists of a C# class with one or more public method with one or more parameters. Similarly to command handlers, Fulcrum doesn't mandate any particular implementation approach for the queries themselves. They can use Entity Framework, Dapper, neo4j, redis, or anything for which a C# provider can be found. The query system includes a common method of pagination and while it is a relatively straightforward approach, it's possible not every conceivable query provider would support it.

Like commands, queries can also be restricted to user's with a specified claim using the RequiresClaim attribute.

## Command API

The command API is hosted by the seed API and lives at /api/commands. This endpoint returns a JSON structure representing all of the commands that the app can publish and is claims-aware. Each command entry returns REST-ish link elements which include links to individual command details as well as the URL to publish it to. The command entry contains all of the commands properties, as well as a series of metadata properties which contain an empty javascript object model representation of the command and a JSON schema representation of the command, which includes validation information obtained from the command's System.Data.Annotations attributes.

## Query API

## Command Service (Javscript)

## Query Service (Javascript)

## Roadmap