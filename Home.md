# Fulcrum

## Goals

If you compare two web applications with different feature sets, they will still have a lot of common code. Business related concepts such as user accounts, security groups, permissions often overlap, but there is also a lot of common code to handle the basic mechanics of the app, such as the front end UI talking to the back end API, validation, and authorization. It's this latter category of infrastructure duplication that Fulcrum core aims to address, while the Fulcrum seed project provides a default set of common business concepts.

Rather than functioning as an over-arching framework which touches all aspects of the system's design and implementation, such as Ruby on Rails or the other frameworks it inspired, Fulcrum's goal is to act as a glue library which makes it easy for a back end developer to expose a consistent and easy to consume API for the front end developer. 

## What It Isn't

Although the seed project lays out some general blueprints, it's not the goal or intention of Fulcrum to dictate the specific architecture of either the web UI or the server-side system. In this sense, it can be seen to act as something like an anti-corruption layer (DDD) or service facade (PEAA) between the internal architecture of your server and of your client app, allowing each to be designed in the manner most appropriate to its circumstances.

## Commands

## Queries

## Command API

## Query API

## Command Service (Javscript)

## Query Service (Javascript)

## Roadmap