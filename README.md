# Awesome GraphQL with stars

> A query language and runtime for APIs that prioritizes precise data fetching and strongly typed schemas.

## Contents

* [Specifications](#specifications)
* [Federation & Schema Composition](#federation--schema-composition)
* [Foundations](#foundations)
* [Communities](#communities)
* [Meetups](#meetups)
* [Implementations](#implementations)
* [Tools](#tools)
* [Databases & Data Platforms](#databases--data-platforms)
* [Services](#services)
* [Tutorials](#tutorials)
* [Books](#books)
* [Videos](#videos)
* [Podcasts](#podcasts)
* [Style Guides](#style-guides)
* [Blogs](#blogs)
* [Posts](#posts)

<a name="spec" />

## Specifications

* [GraphQL](https://github.com/graphql/graphql-spec) ⭐ 14,599 | 🐛 198 | 🌐 HTML | 📅 2026-11-24 - Working draft of the specification for GraphQL.
* [GraphQL over HTTP](https://github.com/graphql/graphql-over-http) ⭐ 430 | 🐛 25 | 🌐 HTML | 📅 2026-11-12 - Working draft of "GraphQL over HTTP" specification.
* [OpenCRUD](https://github.com/opencrud/opencrud) ⭐ 391 | 🐛 35 | 📅 2022-07-21 - CRUD API specification for GraphQL databases.
* [GraphQL Relay](https://relay.dev/docs/guides/graphql-server-specification/) - Relay-compliant GraphQL server specification.
* [GraphQXL](https://gabotechs.github.io/graphqxl/) - Extension of the GraphQL language for creating large, scalable server-side schemas.
* [GraphQL Scalars](https://www.graphql-scalars.com/) - Hosts community-defined custom scalar specifications for use with `@specifiedBy`.
* [Apollo Technical Specifications](https://specs.apollo.dev/) - Registry of Apollo's versioned GraphQL schema and protocol specifications.
* [Apollo Link](https://specs.apollo.dev/link/v1.0/) - Draft specification for linking a GraphQL schema to external schemas and importing their definitions.
* [Apollo Incremental Delivery](https://specs.apollo.dev/incremental/v0.2/) - Specification for the response format and client behavior used with `@defer` and `@stream`.

## Federation & Schema Composition

### Specification

* [GraphQL Federation](https://graphql.github.io/graphql-federation-spec/) - Prerelease working draft for composing independently developed GraphQL schemas into a unified graph.
* [Apollo Federation](https://specs.apollo.dev/federation/v2.9/) - Apollo's specification for composing subgraphs into a federated supergraph.
* [Apollo Join](https://specs.apollo.dev/join/v0.3/) - Specification for describing subgraphs and field resolution in a supergraph schema.

### Implementations & Platforms

* [graphql-mesh](https://github.com/ardatan/graphql-mesh) ⭐ 3,515 | 🐛 185 | 🌐 TypeScript | 📅 2026-12-03 - A GraphQL federation framework for unifying GraphQL, REST, OpenAPI, SOAP, gRPC, and other API services.
* [WunderGraph Cosmo](https://github.com/wundergraph/cosmo) ⭐ 1,292 | 🐛 176 | 🌐 TypeScript | 📅 2026-12-03 - Open source GraphQL federation solution with schema registry, composition checks, analytics, metrics, tracing, and routing.
* [federation-jvm](https://github.com/apollographql/federation-jvm) ⭐ 274 | 🐛 17 | 🌐 Java | 📅 2026-11-27 - Apollo Federation on the JVM.
* [graphql-orchestrator-java](https://github.com/graph-quilt/graphql-orchestrator-java) ⭐ 75 | 🐛 14 | 🌐 Groovy | 📅 2025-01-29 - Orchestrator and gateway library that combines schemas from multiple GraphQL microservices using schema stitching and Apollo Federation directives.

### Examples

* [dgs-federation-example](https://github.com/Netflix/dgs-federation-example) ⭐ 114 | 🐛 21 | 🌐 Kotlin | 📅 2023-09-05 - A Netflix DGS federation example.
* [graphql-java-kickstart-federation-example](https://github.com/setchy/graphql-java-kickstart-federation-example) ⚠️ Archived - A GraphQL Java Kickstart federation example.
* [Mocked Managed Federation - Apollo Server 3](https://github.com/setchy/apollo-server-3-mocked-federation) ⚠️ Archived - Example of mocking a managed federation subgraph using Apollo Server 3.x.
* [Mocked Managed Federation - Apollo Server 4](https://github.com/setchy/apollo-server-4-mocked-federation) ⚠️ Archived - Example of mocking a managed federation subgraph using Apollo Server 4.x.

### Posts

* [GraphQL federation example with Apollo Federation and Apollo GraphOS](https://cube.dev/blog/graphql-federation-example-with-apollo-federation-and-apollo-graphos) - Tutorial for federating services with Apollo Federation, GraphOS, and Cube.
* [GraphQL federation with Hasura GraphQL Engine and Cube](https://cube.dev/blog/graphql-federation-with-hasura-graphql-engine) - Tutorial for federating Hasura and Cube GraphQL APIs.

<a name="foundation" />

## Foundations

* [GraphQL Foundation](https://graphql.org/foundation/) - Organization supporting GraphQL under the Linux Foundation.

<a name="community" />

## Communities

* [Discord - GraphQL](https://discord.graphql.org/) - Official GraphQL.org Discord channel.
* [GraphQL Weekly](https://www.graphqlweekly.com/) - A weekly newsletter highlighting resources and news from the GraphQL community.
* [Apollo GraphQL Community](https://community.apollographql.com/) - Connect with other developers and share knowledge about every part of the Apollo GraphQL platform.
* [Discord - Reactiflux](http://join.reactiflux.com/) - Join `#help-graphql` on the Reactiflux Discord server.
* [Facebook](https://www.facebook.com/groups/795330550572866/) - Group for discussions, articles and knowledge sharing.
* [X](https://x.com/search?q=%23GraphQL) - Use the hashtag `#graphql`.
* [Stack Overflow](https://stackoverflow.com/questions/tagged/graphql) - Questions and answers using the tag `graphql`.
* [GraphQL APIs](https://github.com/APIs-guru/graphql-apis) ⭐ 4,705 | 🐛 4 | 📅 2024-09-26 - A collective list of public GraphQL APIs.
* [/r/GraphQL](https://www.reddit.com/r/graphql/) - A subreddit for GraphQL news, resources, and discussions.

<a name="meetup" />

## Meetups

* [Relay Meetup](https://relaymeetup.com/) - A global, online meetup on Relay, the GraphQL client.
* [Amsterdam](https://www.meetup.com/Amsterdam-GraphQL-Meetup/) - Local GraphQL meetup community.
* [Bangalore](https://www.meetup.com/graphql-bangalore/) - Local GraphQL meetup community.
* [Berlin](https://www.meetup.com/graphql-berlin/) - Local GraphQL meetup community.
* [Buenos Aires](https://www.meetup.com/es-ES/GraphQL-BA/) - Local GraphQL meetup community.
* [Copenhagen](https://www.meetup.com/Copenhagen-GraphQL-Meetup-Group/) - Local GraphQL meetup community.
* [Dallas-Fort Worth](https://www.meetup.com/DFW-GraphQL-Meetup/) - Local GraphQL meetup community.
* [Hamburg](https://www.meetup.com/GraphQL-Hamburg/) - Local GraphQL meetup community.
* [London](https://www.meetup.com/GraphQL-London/) - Local GraphQL meetup community.
* [Melbourne](https://www.meetup.com/GraphQL-Melbourne/) - Local GraphQL meetup community.
* [Munich](https://www.meetup.com/GraphQL-Munich/) - Local GraphQL meetup community.
* [New York City](https://www.meetup.com/GraphQL-NYC/) - Local GraphQL meetup community.
* [San Francisco](https://www.meetup.com/GraphQL-SF/) - Local GraphQL meetup community.
* [Seattle](https://www.meetup.com/Seattle-GraphQL/) - Local GraphQL meetup community.
* [Sydney](https://www.meetup.com/GraphQL-Sydney/) - Local GraphQL meetup community.
* [Tel Aviv](https://www.meetup.com/GraphQL-TLV/) - Local GraphQL meetup community.
* [Wrocław](https://www.meetup.com/GraphQL-Wroclaw/) - Local GraphQL meetup community.
* [Singapore](https://www.meetup.com/GraphQL-SG/) - Local GraphQL meetup community.
* [Zurich](https://www.meetup.com/GraphQL-Zurich/) - Local GraphQL meetup community.

<a name="impl" />

## Implementations

<a name="js" />

### JavaScript/TypeScript

* [graphql-js](https://github.com/graphql/graphql-js) ⭐ 20,352 | 🐛 118 | 🌐 TypeScript | 📅 2026-12-03 - A reference implementation of GraphQL for JavaScript.
* [graphql-jit](https://github.com/zalando-incubator/graphql-jit) ⭐ 1,087 | 🐛 23 | 🌐 TypeScript | 📅 2026-11-20 - GraphQL execution using a JIT compiler.
* [Gra**fast**](https://grafast.org) - A cutting edge planning and execution engine for GraphQL.

#### Clients

* [apollo-client](https://github.com/apollographql/apollo-client) ⭐ 19,781 | 🐛 412 | 🌐 TypeScript | 📅 2026-12-03 - A production-ready GraphQL client for TypeScript and JavaScript with caching, framework integrations, and developer tools.
* [aws-amplify](https://github.com/aws-amplify/amplify-js) ⭐ 9,556 | 🐛 524 | 🌐 TypeScript | 📅 2026-12-01 - A JavaScript library for building applications with AWS cloud services, including GraphQL APIs through AWS AppSync.
* [Graffle](https://github.com/graffle-js/graffle) ⭐ 6,116 | 🐛 69 | 🌐 TypeScript | 📅 2026-05-11 - A minimal, extensible, type-safe GraphQL client for JavaScript and TypeScript runtimes.
* [graphqurl](https://github.com/hasura/graphqurl) ⭐ 3,376 | 🐛 43 | 🌐 JavaScript | 📅 2025-02-13 - Curl for GraphQL with autocomplete, subscriptions, and GraphiQL, plus a universal JavaScript GraphQL client.
* [graphql-zeus](https://github.com/graphql-editor/graphql-zeus) ⭐ 1,976 | 🐛 59 | 🌐 TypeScript | 📅 2026-04-07 - Generates type-safe JavaScript and TypeScript GraphQL clients with autocomplete.
* [HyperFetch](https://github.com/BetterTyped/hyper-fetch) ⭐ 1,345 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-02 - Type-safe data fetching framework whose GraphQL adapter sends typed queries and mutations over HTTP and subscriptions over WebSocket, with caching, retries, and React hooks.
* [gqty](https://github.com/gqty-dev/gqty) ⭐ 1,038 | 🐛 63 | 🌐 TypeScript | 📅 2026-12-02 - No-query-language GraphQL client for TypeScript.
* [genql](https://github.com/remorses/genql) ⭐ 979 | 🐛 10 | 🌐 TypeScript | 📅 2026-10-06 - Type safe TypeScript client for any GraphQL API.
* [zodql](https://github.com/mattiasahlsen/zodql) ⭐ 3 | 🐛 1 | 🌐 TypeScript | 📅 2026-09-21 - Type-safe GraphQL client that uses Zod schemas as the single source of truth to build queries, infer response types, and validate responses at runtime.
* [typescript-graphql-request](https://graphql-code-generator.com/docs/plugins/typescript-graphql-request) - Use GraphQL Request as a fully typed SDK.

##### Frontend Framework Integrations

* [vue-apollo](https://github.com/vuejs/apollo) ⭐ 6,020 | 🐛 279 | 🌐 TypeScript | 📅 2026-11-05 - Apollo Client integration for Vue.js.
* [apollo-angular](https://github.com/the-guild-org/apollo-angular) ⭐ 1,511 | 🐛 32 | 🌐 TypeScript | 📅 2026-09-11 - Apollo Client integration for Angular with declarative data fetching and caching.
* [svelte-apollo](https://github.com/timhall/svelte-apollo) ⭐ 941 | 🐛 33 | 🌐 TypeScript | 📅 2023-08-03 - Svelte integration for Apollo GraphQL.
* [sveltekit-kitql](https://github.com/jycouet/kitql) ⭐ 452 | 🐛 11 | 🌐 TypeScript | 📅 2026-12-03 - A collection of tools for building SvelteKit applications with GraphQL.
* [apollo-elements](https://github.com/apollo-elements/apollo-elements) ⭐ 423 | 🐛 1 | 🌐 TypeScript | 📅 2026-10-29 - GraphQL web components that work in any frontend framework.
* [ember-apollo-client](https://github.com/ember-graphql/ember-apollo-client) ⭐ 279 | 🐛 33 | 🌐 JavaScript | 📅 2026-10-30 - An ember-cli addon for Apollo Client and GraphQL.

###### React

* [relay](https://github.com/facebook/relay) ⭐ 18,985 | 🐛 885 | 🌐 Rust | 📅 2026-12-02 - JavaScript framework for building data-driven React applications.
* [urql](https://github.com/urql-graphql/urql) ⭐ 8,989 | 🐛 40 | 🌐 TypeScript | 📅 2026-12-03 - A customizable GraphQL client with framework bindings and extensible caching.
* [graphql-hooks](https://github.com/nearform/graphql-hooks) ⭐ 1,886 | 🐛 11 | 🌐 TypeScript | 📅 2026-10-29 - Minimal hooks-first GraphQL client with caching and server-side rendering support.
* [mst-gql](https://github.com/mobxjs/mst-gql) ⭐ 691 | 🐛 89 | 🌐 JavaScript | 📅 2024-09-03 - Bindings for mobx-state-tree and GraphQL.
* [micro-graphql-react](https://github.com/arackaf/micro-graphql-react) ⭐ 524 | 🐛 22 | 🌐 JavaScript | 📅 2024-06-22 - A lightweight React GraphQL client with simple caching and support for service-worker caching through GET requests.
* [react-apollo](https://www.apollographql.com/docs/react/) - The core @apollo/client library provides built-in integration with React.

#### Servers

* [apollo-server](https://github.com/apollographql/apollo-server) ⭐ 13,956 | 🐛 80 | 🌐 TypeScript | 📅 2026-12-03 - A spec-compliant, production-ready JavaScript GraphQL server for schema-first development with standalone and web framework integrations.
* [graphql-yoga](https://github.com/graphql-hive/graphql-yoga) ⭐ 8,542 | 🐛 148 | 🌐 TypeScript | 📅 2026-12-01 - A fully featured GraphQL server built on the WHATWG Fetch API for deployment in any JavaScript environment.
* [mercurius](https://github.com/mercurius-js/mercurius) ⭐ 2,493 | 🐛 76 | 🌐 JavaScript | 📅 2026-11-30 - GraphQL plugin for Fastify.
* [koa-graphql](https://github.com/graphql-community/koa-graphql) ⭐ 839 | 🐛 6 | 🌐 TypeScript | 📅 2023-01-24 - GraphQL Koa Middleware.
* [graphql-helix](https://github.com/contra/graphql-helix) ⚠️ Archived - A highly evolved GraphQL HTTP Server.
* [pylon](https://github.com/getcronit/pylon) ⭐ 377 | 🐛 34 | 🌐 TypeScript | 📅 2026-11-09 - Write full-feature APIs with just functions. No more boilerplate code, no more setup. Just write functions and deploy.
* [gql](https://github.com/deno-libs/gql) ⭐ 205 | 🐛 0 | 🌐 TypeScript | 📅 2026-08-10 - Universal GraphQL HTTP middleware for Deno.
* [graphitejs](https://github.com/graphitejs/server) ⭐ 122 | 🐛 21 | 🌐 JavaScript | 📅 2026-12-03 - Node.js framework for GraphQL.
* [hapi-graphql](https://github.com/SimonDegraeve/hapi-graphql) ⭐ 112 | 🐛 8 | 🌐 JavaScript | 📅 2018-02-22 - Create a GraphQL HTTP server with Hapi.
* [graphql-api-koa](https://github.com/jaydenseric/graphql-api-koa) ⭐ 52 | 🐛 1 | 🌐 JavaScript | 📅 2022-11-06 - GraphQL Koa middleware that implements GraphQL.js from scratch and supports native ESM.
* [hapi-plugin-graphiql](https://github.com/rse/hapi-plugin-graphiql) ⭐ 21 | 🐛 3 | 🌐 CSS | 📅 2020-09-03 - HAPI plugin for GraphiQL integration.
* [graphql-koa-scripts](https://github.com/ryanhs/graphql-koa-scripts) ⚠️ Archived - GraphQL Koa 1 file simplified. Useful for quick test.
* [Booster framework](https://booster.cloud/) - Open-source serverless framework that generates GraphQL queries, mutations, and subscriptions from application models.

##### Databases & ORMs

* [join-monster](https://github.com/join-monster/join-monster) ⭐ 2,694 | 🐛 32 | 🌐 JavaScript | 📅 2025-08-06 - A GraphQL-to-SQL query execution layer for batch data fetching.
* [graphql-sequelize](https://github.com/mickhansen/graphql-sequelize) ⭐ 1,881 | 🐛 1 | 🌐 JavaScript | 📅 2022-11-16 - Sequelize helpers for GraphQL.
* [graphql-bookshelf](https://github.com/brysgo/graphql-bookshelf) ⭐ 184 | 🐛 38 | 🌐 JavaScript | 📅 2023-01-11 - Some help defining GraphQL schema around BookshelfJS models.
* [Simfinity.js](https://github.com/simtlix/simfinity.js) ⭐ 12 | 🐛 16 | 🌐 JavaScript | 📅 2026-11-28 - Generates GraphQL queries, mutations, relationships, and MongoDB or PostgreSQL storage from GraphQL object types.

##### PubSub

* [graphql-ably-pubsub](https://github.com/ably-labs/graphql-ably-pubsub) ⭐ 9 | 🐛 1 | 🌐 TypeScript | 📅 2022-09-13 - Ably PubSub implementation for GraphQL to publish mutation updates and subscribe to the result through a subscription query.

#### Custom Scalars

* [graphql-scalars](https://github.com/graphql-hive/graphql-scalars) ⭐ 1,932 | 🐛 60 | 🌐 TypeScript | 📅 2026-10-15 - A library of custom GraphQL Scalars for creating precise type-safe GraphQL schemas.

#### Schema Builders

* [type-graphql](https://github.com/MichalLytek/type-graphql) ⭐ 8,092 | 🐛 119 | 🌐 TypeScript | 📅 2026-11-17 - Creates GraphQL schemas and resolvers with TypeScript classes and decorators.
* [graphql-nexus](https://github.com/graphql-nexus/nexus) ⭐ 3,428 | 🐛 253 | 🌐 TypeScript | 📅 2023-11-19 - Code-First, Type-Safe, GraphQL Schema Construction.
* [pothos](https://github.com/hayes/pothos) ⭐ 2,628 | 🐛 69 | 🌐 TypeScript | 📅 2026-12-02 - Plugin-based GraphQL schema builder for TypeScript.
* [garph](https://github.com/stepci/garph) ⭐ 1,310 | 🐛 27 | 🌐 TypeScript | 📅 2024-03-01 - Full-stack framework for building type-safe GraphQL APIs in TypeScript.
* [gqloom](https://github.com/modevol-com/gqloom) ⭐ 105 | 🐛 8 | 🌐 TypeScript | 📅 2026-12-01 - GraphQL weaver for TypeScript/JavaScript that weaves GraphQL schema and resolvers using Valibot, Zod, or Yup.
* [fast-graphql](https://github.com/salahlalami/fast-graphql) ⭐ 5 | 🐛 0 | 🌐 JavaScript | 📅 2023-06-11 - GraphQL tools to structure and combine resolvers and merge schema definitions for Node.js, Next.js, and Apollo Server.

#### Code Generation & Typed Documents

* [graphql-code-generator](https://github.com/dotansimha/graphql-code-generator) ⭐ 11,272 | 🐛 462 | 🌐 TypeScript | 📅 2026-12-03 - GraphQL code generator with flexible support for custom plugins and templates such as TypeScript, React Hooks, and resolver signatures.
* [gql.tada](https://github.com/0no-co/gql.tada) ⭐ 2,979 | 🐛 15 | 🌐 TypeScript | 📅 2026-11-28 - GraphQL document authoring library, inferring the result and variables types of GraphQL queries and fragments in the TypeScript type system.
* [graphql-to-type](https://github.com/lkster/graphql-to-type) ⭐ 6 | 🐛 0 | 🌐 TypeScript | 📅 2024-01-21 - GraphQL query parser written entirely in TypeScript's type system for creating interfaces from a provided query.

#### Miscellaneous

* [graphql-tools](https://github.com/ardatan/graphql-tools) ⭐ 5,439 | 🐛 45 | 🌐 TypeScript | 📅 2026-12-03 - Utilities for building, mocking, and stitching GraphQL schemas.
* [graphql-shield](https://github.com/maticzav/graphql-shield) ⭐ 3,574 | 🐛 109 | 🌐 TypeScript | 📅 2026-11-30 - Library for creating a permission layer for a GraphQL API.
* [graphql-tag](https://github.com/apollographql/graphql-tag) ⭐ 2,324 | 🐛 98 | 🌐 TypeScript | 📅 2026-12-02 - A JavaScript template literal tag that parses GraphQL queries.
* [graphql-cli](https://github.com/urigo/graphql-cli) ⭐ 2,018 | 🐛 51 | 🌐 TypeScript | 📅 2026-11-24 - A command line tool for common GraphQL development workflows.
* [graphql-ws](https://github.com/enisdenjo/graphql-ws) ⭐ 1,874 | 🐛 11 | 🌐 TypeScript | 📅 2026-11-17 - Coherent, zero-dependency, lazy, simple, GraphQL over WebSocket Protocol compliant server and client.
* [graphql-relay-js](https://github.com/graphql/graphql-relay-js) ⭐ 1,546 | 🐛 25 | 🌐 TypeScript | 📅 2026-12-01 - A library to help construct a graphql-js server supporting react-relay.
* [graphql-modules](https://github.com/graphql-hive/graphql-modules) ⭐ 1,327 | 🐛 52 | 🌐 TypeScript | 📅 2026-11-24 - Modularizes GraphQL schemas and resolvers into reusable, testable feature units.
* [eslint-plugin-graphql](https://github.com/apollographql/eslint-plugin-graphql) ⭐ 1,215 | 🐛 101 | 🌐 JavaScript | 📅 2026-12-02 - An ESLint plugin that checks your GraphQL strings against a schema.
* [graphql-compose](https://github.com/graphql-compose/graphql-compose) ⭐ 1,210 | 🐛 83 | 🌐 TypeScript | 📅 2026-11-24 - Tool for constructing flexible GraphQL schemas from different data sources via plugins.
* [graphql-config](https://github.com/graphql-hive/graphql-config) ⭐ 1,198 | 🐛 33 | 🌐 TypeScript | 📅 2026-11-20 - Provides shared configuration for GraphQL tools, editors, and IDEs.
* [graphql-middleware](https://github.com/maticzav/graphql-middleware) ⭐ 1,147 | 🐛 44 | 🌐 TypeScript | 📅 2026-11-30 - Split up your GraphQL resolvers in middleware functions.
* [sofa](https://github.com/graphql-hive/SOFA) ⭐ 1,120 | 🐛 40 | 🌐 TypeScript | 📅 2026-09-09 - Generates RESTful APIs from a GraphQL server.
* [GraphQL Constraint Directive](https://github.com/confuser/graphql-constraint-directive) ⭐ 576 | 🐛 45 | 🌐 JavaScript | 📅 2026-12-02 - Allows `@constraint` directives to validate input data, inspired by the Constraints Directives RFC and OpenAPI.
* [graphql-let](https://github.com/piglovesyou/graphql-let) ⭐ 452 | 🐛 62 | 🌐 TypeScript | 📅 2026-11-20 - Webpack loader for importing type-protected code generation results directly from GraphQL documents.
* [graphql-live-query](https://github.com/n1ru4l/graphql-live-query) ⭐ 445 | 🐛 53 | 🌐 TypeScript | 📅 2026-12-01 - Realtime GraphQL Live Queries with JavaScript.
* [graphback](https://github.com/aerogear/graphback) ⚠️ Archived - Framework and CLI to add a GraphQLCRUD API layer to a GraphQL server using data models.
* [graphql-normalizr](https://github.com/monojack/graphql-normalizr) ⭐ 196 | 🐛 0 | 🌐 JavaScript | 📅 2024-02-15 - Normalize GraphQL responses for persisting in the client cache/state.
* [graphql-toolkit](https://github.com/ardatan/graphql-toolkit) ⭐ 166 | 🐛 0 | 📅 2020-05-25 - A set of utils for faster development of GraphQL tools (Schema and documents loading, Schema merging and more).
* [babel-plugin-graphql](https://github.com/ooflorent/babel-plugin-graphql) ⚠️ Archived - Babel plugin that compiles GraphQL tagged template strings.
* [graphqlgate](https://github.com/oslabs-beta/GraphQL-Gate) ⭐ 56 | 🐛 14 | 🌐 TypeScript | 📅 2022-08-20 - GraphQL rate-limiting library with query complexity analysis for Node.js.
* [microfiber](https://github.com/anvilco/graphql-introspection-tools) ⭐ 41 | 🐛 7 | 🌐 JavaScript | 📅 2026-03-18 - Query and manipulate GraphQL introspection query results in useful ways.
* [graphql-shield-generator](https://github.com/omar-dulaimi/graphql-shield-generator) ⭐ 10 | 🐛 0 | 🌐 TypeScript | 📅 2026-07-28 - Emits a GraphQL Shield from your GraphQL schema.
* [graphql-sunset](https://github.com/sophiabits/graphql-sunset) ⭐ 7 | 🐛 0 | 🌐 TypeScript | 📅 2024-08-11 - Quickly and easily add support for the `Sunset` header to your GraphQL server, to better communicate upcoming breaking changes.
* [Validator.js Wrapper Directive](https://github.com/ktutnik/graphql-directive/tree/master/packages/validator) ⭐ 4 | 🐛 1 | 🌐 TypeScript | 📅 2023-04-09 - Wraps Validator.js functionality in validation directives.
* [load-gql](https://github.com/KunalSin9h/load-gql) ⭐ 3 | 🐛 0 | 🌐 TypeScript | 📅 2023-10-10 - A tiny, zero dependency GraphQL schema loader from files and folders.

<a name="js-example" />

#### JavaScript Examples

* [Next.js TypeScript and GraphQL Example](https://github.com/vercel/next.js/tree/canary/examples/with-typescript-graphql) ⭐ 143,935 | 🐛 4,172 | 🌐 JavaScript | 📅 2026-12-03 - Type-protected GraphQL example on Next.js running graphql-codegen under the hood.
* [React Starter Kit](https://github.com/kriasoft/react-starter-kit) ⭐ 23,732 | 🐛 11 | 🌐 TypeScript | 📅 2026-11-09 - Frontend starter kit using React, Relay, GraphQL, and JAMstack architecture.
* [F8 App 2017](https://github.com/fbsamples/f8app) ⚠️ Archived - Source code for the official 2017 F8 app, built with React Native, Relay, and GraphQL.
* [RAN Toolkit](https://github.com/sly777/ran) ⭐ 2,204 | 🐛 89 | 🌐 JavaScript | 📅 2026-02-14 - Production-ready toolkit/boilerplate with support for GraphQL, SSR, Hot-reload, CSS-in-JS, caching, and more.
* [SWAPI GraphQL Wrapper](https://github.com/graphql/swapi-graphql) ⭐ 1,063 | 🐛 27 | 🌐 JavaScript | 📅 2026-05-25 - A GraphQL schema and server wrapping SWAPI.
* [Relay TodoMVC](https://github.com/taion/relay-todomvc) ⭐ 158 | 🐛 41 | 🌐 JavaScript | 📅 2026-12-02 - TodoMVC example with Relay and routing.
* [Apollo React example for GitHub GraphQL API](https://github.com/katopz/react-apollo-graphql-github-example) ⚠️ Archived - Example using Apollo React with the GitHub GraphQL API and Create React App.
* [Apollo Server tools documentation](https://www.apollographql.com/docs/apollo-server/) - Documentation, tutorial and examples for building GraphQL server and connecting to SQL, MongoDB and REST endpoints.
* [VulcanJS](http://vulcanjs.org) - Full-stack React and GraphQL framework.

<a name="ts-example" />

#### TypeScript Examples

* [Node.js API Starter](https://github.com/kriasoft/graphql-starter-kit) ⭐ 3,965 | 🐛 9 | 🌐 TypeScript | 📅 2024-11-10 - Monorepo starter with a code-first GraphQL API, PostgreSQL, React, and Joy UI.
* [Next.js Apollo TypeScript Starter](https://github.com/nikitowsky/next-advanced-apollo-starter) ⭐ 274 | 🐛 4 | 🌐 TypeScript | 📅 2026-01-21 - Next.js starter project focused on developer experience.
* [GraphQL Starter](https://github.com/cerinoligutom/GraphQL-Starter) ⭐ 113 | 🐛 9 | 🌐 TypeScript | 📅 2026-02-11 - A boilerplate for TypeScript + Node Express + Apollo GraphQL APIs.
* [Next.js Advanced GraphQL CRUD MongoDB Starter](https://github.com/salahlalami/starter-graphql-next-js) ⭐ 31 | 🐛 7 | 🌐 TypeScript | 📅 2023-06-11 - Generic CRUD starter with an advanced Apollo GraphQL server, Next.js, MongoDB, and TypeScript.

<a name="rb" />

### Ruby

* [graphql-ruby](https://github.com/rmosolgo/graphql-ruby) ⭐ 5,440 | 🐛 80 | 🌐 Ruby | 📅 2026-12-03 - Ruby implementation of GraphQL with tools for defining schemas, executing queries, and serving subscriptions.
* [graphql-batch](https://github.com/Shopify/graphql-batch) ⭐ 1,440 | 🐛 17 | 🌐 Ruby | 📅 2026-07-27 - Query batching executor for the GraphQL Ruby gem.
* [agoo](https://github.com/ohler55/agoo) ⭐ 934 | 🐛 3 | 🌐 C | 📅 2026-11-24 - High-performance Ruby web server with GraphQL support.
* [GQLi](https://github.com/contentful-labs/gqli.rb) ⭐ 210 | 🐛 11 | 🌐 Ruby | 📅 2022-09-08 - A GraphQL client and DSL for writing queries in native Ruby.
* [graphql-auth](https://github.com/o2web/graphql-auth) ⚠️ Archived - A JWT auth wrapper working with devise.

<a name="rb-example" />

#### Ruby Examples

* [agoo-demo](https://github.com/ohler55/agoo/tree/develop/example/graphql) ⭐ 934 | 🐛 3 | 🌐 C | 📅 2026-11-24 - Use of the Agoo server to demonstrate a simple GraphQL application.
* [rails-devise-graphql](https://github.com/zauberware/rails-devise-graphql) ⭐ 283 | 🐛 12 | 🌐 Ruby | 📅 2023-01-19 - Rails 6 boilerplate with Devise, GraphQL, and JWT authentication.
* [github-graphql-rails-example](https://github.com/github/github-graphql-rails-example) ⚠️ Archived - Example Rails app using GitHub's GraphQL API.
* [graphql-ruby-demo](https://github.com/rmosolgo/graphql-ruby-demo) ⭐ 215 | 🐛 4 | 🌐 Ruby | 📅 2017-11-21 - Use graphql-ruby to expose a Rails app.
* [relay-rails-blog](https://github.com/gauravtiwari/relay-rails-blog) ⚠️ Archived - Demo weblog powered by GraphQL, Relay, and a standard Rails application.
* [relay-on-rails](https://github.com/nethsix/relay-on-rails) ⭐ 43 | 🐛 0 | 🌐 Ruby | 📅 2015-10-30 - Barebones starter kit for Relay application with Rails GraphQL server.
* [to\_eat\_app](https://github.com/jcdavison/to_eat_app) ⭐ 13 | 🐛 0 | 🌐 JavaScript | 📅 2016-08-02 - Sample GraphQL, Rails, and Relay application with a related three-part article series.

<a name="php" />

### PHP

* [graphql-php](https://github.com/webonyx/graphql-php) ⭐ 4,703 | 🐛 69 | 🌐 PHP | 📅 2026-12-03 - A PHP port of GraphQL reference implementation.
* [wp-graphql](https://github.com/wp-graphql/wp-graphql) ⭐ 3,798 | 🐛 151 | 🌐 PHP | 📅 2026-12-02 - GraphQL API for WordPress.
* [lighthouse](https://github.com/nuwave/lighthouse) ⭐ 3,489 | 🐛 126 | 🌐 PHP | 📅 2026-12-02 - A PHP package that allows to serve a GraphQL endpoint from your Laravel application.
* [graphql-laravel](https://github.com/rebing/graphql-laravel) ⭐ 2,223 | 🐛 1 | 🌐 PHP | 📅 2026-11-28 - Laravel package for building GraphQL APIs with webonyx/graphql-php.
* [siler](https://github.com/leocavalcante/siler) ⚠️ Archived - Plain-old functions providing a declarative API for GraphQL servers with Subscriptions support.
* [overblog/graphql-bundle](https://github.com/overblog/GraphQLBundle) ⭐ 794 | 🐛 139 | 🌐 PHP | 📅 2026-11-21 - This bundle provides tools to build a complete GraphQL server in your Symfony App. Supports react-relay.
* [graphqlite](https://github.com/thecodingmachine/graphqlite) ⭐ 577 | 🐛 22 | 🌐 MDX | 📅 2026-12-01 - Framework agnostic library that allows you to write GraphQL server by annotating your PHP classes.
* [graphql-relay-php](https://github.com/ivome/graphql-relay-php) ⭐ 269 | 🐛 3 | 🌐 PHP | 📅 2023-10-20 - Relay helpers for webonyx/graphql-php implementation of GraphQL.
* [jerowork/graphql-schema-builder](https://github.com/jerowork/graphql-attribute-schema) ⭐ 18 | 🐛 0 | 🌐 PHP | 📅 2026-06-19 - Easily build your GraphQL schema for webonyx/graphql-php using PHP attributes instead of large configuration arrays.
* [graphql-request-builder](https://github.com/panvid/php-graphql-request-builder) ⚠️ Archived - Builds request payload in GraphQL structure.
* [Drupal GraphQL](https://www.drupal.org/project/graphql) - Drupal module for crafting and exposing GraphQL schemas.

<a name="php-example" />

#### PHP Examples

* [siler-graphql](https://github.com/leocavalcante/siler/tree/main/examples/graphql) ⚠️ Archived - An example GraphQL server written with Siler.

<a name="py" />

### Python

* [graphene](https://github.com/graphql-python/graphene) ⭐ 8,242 | 🐛 118 | 🌐 Python | 📅 2025-09-04 - A package for creating GraphQL schemas/types in a Pythonic easy way.
* [strawberry](https://github.com/strawberry-graphql/strawberry) ⭐ 4,734 | 🐛 353 | 🌐 Python | 📅 2026-12-02 - Python GraphQL library that uses type annotations to define schemas.
* [graphene-django](https://github.com/graphql-python/graphene-django) ⭐ 4,395 | 🐛 167 | 🌐 Python | 📅 2026-06-24 - A Django integration for Graphene.
* [Ariadne](https://github.com/mirumee/ariadne) ⭐ 2,350 | 🐛 41 | 🌐 Python | 📅 2026-10-07 - Library for implementing GraphQL servers using a schema-first approach. Asynchronous query execution, batteries included for ASGI, WSGI and popular web frameworks with comprehensive documentation.
* [flask-graphql](https://github.com/graphql-python/flask-graphql) ⭐ 1,339 | 🐛 41 | 🌐 Python | 📅 2023-01-03 - Adds GraphQL support to your Flask application.
* [sgqlc](https://github.com/profusion/sgqlc) ⭐ 558 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - Simple GraphQL Client makes working with GraphQL API responses easier in Python.
* [graphql-core](https://github.com/graphql-python/graphql-core) ⭐ 536 | 🐛 28 | 🌐 Python | 📅 2026-11-26 - Python port of the GraphQL.js reference implementation.
* [django-graphql-auth](https://github.com/PedroBern/django-graphql-auth) ⭐ 331 | 🐛 72 | 🌐 Python | 📅 2024-08-06 - Django registration and authentication with GraphQL.
* [python-graphql-client](https://github.com/prisma-labs/python-graphql-client) ⭐ 155 | 🐛 9 | 🌐 Python | 📅 2020-09-30 - Simple GraphQL client for Python 2.7+.
* [graphql-relay-py](https://github.com/graphql-python/graphql-relay-py) ⭐ 143 | 🐛 12 | 🌐 Python | 📅 2023-02-27 - A library for building GraphQL servers that support the Relay server specification.
* [graphene-gae](https://github.com/graphql-python/graphene-gae) ⚠️ Archived - Adds GraphQL support to Google AppEngine (GAE).
* [turms](https://github.com/jhnnsrs/turms) ⭐ 76 | 🐛 23 | 🌐 Python | 📅 2026-11-29 - Pythonic GraphQL code generator built around graphql-core and Pydantic.
* [Flask-GraphQL-Auth](https://github.com/rscarrera27/Flask-GraphQL-Auth) ⭐ 63 | 🐛 9 | 🌐 Python | 📅 2023-05-01 - An authentication library for Flask inspired from flask-jwt-extended.
* [tartiflette-aiohttp](https://github.com/tartiflette/tartiflette-aiohttp) ⭐ 63 | 🐛 16 | 🌐 Python | 📅 2023-11-12 - Wrapper for exposing Tartiflette GraphQL APIs over HTTP with aiohttp.
* [graphql-parser](https://github.com/tryolabs/graphql-parser) ⭐ 46 | 🐛 0 | 🌐 Python | 📅 2015-06-23 - GraphQL parser for Python.
* [django-graphiql](https://github.com/GraphQL-python-archive/django-graphiql) ⭐ 35 | 🐛 0 | 🌐 CSS | 📅 2016-08-07 - Integrate GraphiQL easily into your Django project.
* [rath](https://github.com/jhnnsrs/rath) ⭐ 13 | 🐛 4 | 🌐 Python | 📅 2026-11-22 - Apollo-like GraphQL client with asynchronous and synchronous interfaces.
* [graphql-parser-python](https://github.com/tallstreet/graphql-parser-python) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2015-08-30 - A python wrapper around libgraphqlparser.
* [python-graphjoiner](https://github.com/healx/python-graphjoiner) ⭐ 2 | 🐛 0 | 📅 2019-01-24 - Create GraphQL APIs using joins, SQL or otherwise.
* [tartiflette](https://github.com/dailymotion/tartiflette) ⭐ 1 | 🐛 1 | 📅 2026-08-04 - Schema-first asynchronous GraphQL engine for Python.

<a name="py-example" />

#### Python Examples

* [swapi-graphene](https://github.com/graphql-python/swapi-graphene) ⭐ 174 | 🐛 6 | 🌐 Python | 📅 2019-12-03 - GraphQL schema and server using Graphene.
* [Python Backend Tutorial](https://hasura.io/learn/graphql/backend-stack/languages/python/) - Tutorial on creating a GraphQL server with Strawberry and a client with Qlient.

<a name="java" />

### Java

* [graphql-java](https://github.com/graphql-java/graphql-java) ⭐ 6,215 | 🐛 63 | 🌐 Java | 📅 2026-12-01 - GraphQL Java implementation.
* [DGS Framework](https://github.com/Netflix/dgs-framework) ⭐ 3,398 | 🐛 44 | 🌐 Kotlin | 📅 2026-12-03 - A GraphQL server framework for Spring Boot, developed by Netflix.
* [manifold-graphql](https://github.com/manifold-systems/manifold/tree/master/manifold-deps-parent/manifold-graphql) ⭐ 2,767 | 🐛 115 | 🌐 Java | 📅 2026-12-01 - Comprehensive schema-first GraphQL client with type-safe types, queries, and results, no code generators, no POJOs, and no annotations. Includes IDE support for IntelliJ IDEA and Android Studio. See the [Java example](#java-examples) below.
* [graphql-spring-boot](https://github.com/graphql-java-kickstart/graphql-spring-boot) ⚠️ Archived - GraphQL and GraphiQL Spring Framework Boot Starters.
* [graphql-spqr](https://github.com/leangen/GraphQL-SPQR) ⭐ 1,104 | 🐛 94 | 🌐 Java | 📅 2026-01-27 - Java 8+ API for rapid development of GraphQL services.
* [RESTHeart](https://github.com/SoftInstigate/restheart) ⭐ 893 | 🐛 25 | 🌐 Java | 📅 2026-12-03 - Java framework for backends that serves GraphQL APIs on MongoDB declared without code, with fields mapped to queries and aggregations, and runs your own services as plugins.
* [graphql-java-tools](https://github.com/graphql-java-kickstart/graphql-java-tools) ⭐ 823 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-20 - Schema-first graphql-java convenience library that makes it easy to bring your own implementations as data resolvers, inspired by graphql-tools for JS.
* [java-dataloader](https://github.com/graphql-java/java-dataloader) ⭐ 525 | 🐛 20 | 🌐 Java | 📅 2026-11-02 - DataLoader implementation that provides batching and caching to avoid N+1 data-fetching problems.
* [graphql-java-annotations](https://github.com/Enigmatis/graphql-java-annotations) ⭐ 394 | 🐛 5 | 🌐 Java | 📅 2026-09-03 - Provides annotations-based syntax for schema definition with GraphQL Java.
* [graphql-java-servlet](https://github.com/graphql-java-kickstart/graphql-java-servlet) ⭐ 228 | 🐛 24 | 🌐 Java | 📅 2026-12-03 - A framework-agnostic java servlet for exposing graphql-java query endpoints with GET, POST, and multipart uploads.
* [GraphQL JPA Query](https://github.com/introproventures/graphql-jpa-query) ⭐ 208 | 🐛 61 | 🌐 Java | 📅 2026-03-24 - Generates GraphQL query APIs from JPA entity models.
* [SmallRye GraphQL](https://github.com/smallrye/smallrye-graphql) ⭐ 177 | 🐛 148 | 🌐 Java | 📅 2026-12-03 - Implementation of MicroProfile GraphQL with server, client, and tooling support.
* [graphql-java-extended-validation](https://github.com/graphql-java/graphql-java-extended-validation) ⭐ 136 | 🐛 18 | 🌐 Java | 📅 2026-10-20 - Provides extended validation of fields and field arguments for graphql-java.
* [spring-graphql-common](https://github.com/yandooo/spring-graphql-common) ⭐ 135 | 🐛 9 | 🌐 Java | 📅 2017-03-23 - Spring Framework GraphQL Library.
* [MicroProfile GraphQL](https://github.com/microprofile/microprofile-graphql) ⭐ 102 | 🐛 77 | 🌐 Java | 📅 2026-09-24 - Specification for developing portable, code-first GraphQL services with Enterprise Java.
* [Micronaut GraphQL](https://github.com/micronaut-projects/micronaut-graphql) ⭐ 88 | 🐛 27 | 🌐 Java | 📅 2026-12-02 - Official Micronaut integration for building GraphQL Java servers.
* [vertx-dataloader](https://github.com/engagingspaces/vertx-dataloader) ⭐ 73 | 🐛 1 | 🌐 Java | 📅 2017-08-06 - Port of Facebook DataLoader for efficient, asynchronous batching and caching in clustered GraphQL environments.
* [vertx-graphql-service-discovery](https://github.com/engagingspaces/vertx-graphql-service-discovery) ⭐ 53 | 🐛 5 | 🌐 Java | 📅 2021-11-12 - Asynchronous GraphQL service discovery and querying for your microservices.
* [schemagen-graphql](https://github.com/bpatters/schemagen-graphql) ⭐ 49 | 🐛 11 | 🌐 Java | 📅 2018-09-14 - Schema generation and execution package that turns POJO's into a GraphQL Java queryable set of objects. Enables exposing any service as a GraphQL service using Annotations.
* [Light Java GraphQL](https://github.com/networknt/light-graphql-4j) ⭐ 37 | 🐛 10 | 🌐 Java | 📅 2026-11-28 - Lightweight, fast microservices framework with cross-cutting concerns addressed and support for GraphQL schemas.
* [gaphql-java-type-generator](https://github.com/graphql-java/graphql-java-type-generator) ⚠️ Archived - Automatically generates types for use with GraphQL Java.
* [graphql-java-codegen-gradle-plugin](https://github.com/kobylynskyi/graphql-java-codegen-gradle-plugin) ⭐ 19 | 🐛 0 | 📅 2020-04-09 - Schema-first Gradle plugin for generating Java types and resolver interfaces. Works with graphql-java-tools and was inspired by gradle-swagger-generator-plugin.
* [graphql-java-codegen-maven-plugin](https://github.com/kobylynskyi/graphql-java-codegen-maven-plugin) ⭐ 17 | 🐛 0 | 📅 2020-04-09 - Schema-first Maven plugin for generating Java types and resolver interfaces. Works with graphql-java-tools and was inspired by swagger-codegen-maven-plugin.
* [dgs-extended-formatters](https://github.com/setchy/dgs-extended-formatters) ⭐ 7 | 🐛 5 | 🌐 Java | 📅 2026-11-30 - An experimental set of DGS Directives for common formatting use-cases.
* [Spring for GraphQL](https://spring.io/projects/spring-graphql) - Official Spring integration for applications built on GraphQL Java.
* [Vert.x Web GraphQL](https://vertx.io/docs/vertx-web-graphql/java/) - Official GraphQL Java integration for Vert.x Web.
* [graphql-java-generator](https://github.com/graphql-java-generator) - Maven and Gradle plugins that generate both the **client** and the **server** (POJOs and utility classes). The server part is based on graphql-java and hides its boilerplate code.
* [Elide](https://elide.io) - Java library that exposes a JPA-annotated data model as a GraphQL service over a relational database.

#### Custom Scalars

* [graphql-java-extended-scalars](https://github.com/graphql-java/graphql-java-extended-scalars) ⭐ 290 | 🐛 3 | 🌐 Java | 📅 2026-12-01 - Extended scalars for graphql-java.
* [graphql-java-datetime](https://github.com/tailrocks/graphql-java-datetime) ⭐ 153 | 🐛 11 | 🌐 Java | 📅 2026-12-03 - GraphQL ISO Date is a set of RFC 3339 compliant date/time scalar types to be used with graphql-java.

<a name="java-example" />

#### Java Examples

* [graphql-java-kickstart\_samples](https://github.com/graphql-java-kickstart/samples) ⭐ 124 | 🐛 16 | 🌐 Java | 📅 2026-11-28 - Samples for using the GraphQL Java Kickstart projects.
* [graphql-spqr-samples](https://github.com/leangen/graphql-spqr-samples) ⭐ 105 | 🐛 12 | 🌐 JavaScript | 📅 2021-04-10 - An example GraphQL server written with Spring MVC and GraphQL-SPQR.
* [manifold-graphql sample](https://github.com/manifold-systems/manifold-sample-graphql-app) ⭐ 20 | 🐛 1 | 🌐 Java | 📅 2024-07-11 - A simple application, both client and server, demonstrating the Manifold GraphQL library.
* [Spring for GraphQL reference](https://docs.spring.io/spring-graphql/reference/) - Official reference documentation for building GraphQL services with Spring.
* [Spring Boot backend tutorial](https://hasura.io/learn/graphql/backend-stack/languages/java/) - A tutorial creating a GraphQL server and client using Spring Boot and Netflix DGS.

<a name="kotlin" />

### Kotlin

* [graphql-kotlin](https://github.com/ExpediaGroup/graphql-kotlin) ⭐ 1,804 | 🐛 89 | 🌐 Kotlin | 📅 2026-11-22 - GraphQL Kotlin implementation.
* [KGraphQL](https://github.com/aPureBase/KGraphQL) ⭐ 307 | 🐛 57 | 🌐 Kotlin | 📅 2025-09-26 - Pure Kotlin implementation for setting up a GraphQL server.
* [Kobby](https://github.com/ermadmi78/kobby) ⭐ 89 | 🐛 1 | 🌐 Kotlin | 📅 2026-01-17 - Codegen plugin of Kotlin DSL Client by GraphQL schema. The generated DSL supports execution of complex GraphQL queries, mutation and subscriptions in Kotlin with syntax similar to native GraphQL syntax.
* [Graphkt](https://github.com/cufyorg/graphkt) ⭐ 10 | 🐛 1 | 🌐 Kotlin | 📅 2024-04-14 - DSL-based GraphQL server library for Kotlin, backed by graphql-java.

<a name="kotlin-example" />

#### Kotlin Examples

* [manifold-graphql sample](https://github.com/manifold-systems/manifold-sample-kotlin-app) ⭐ 3 | 🐛 0 | 🌐 Kotlin | 📅 2024-03-20 - A simple GraphQL application, both client and server, demonstrating the Manifold GraphQL library with Kotlin.

<a name="c" />

### C/C++

* [libgraphqlparser](https://github.com/graphql/libgraphqlparser) ⚠️ Archived - A GraphQL query parser in C++ with C and C++ APIs.
* [cppgraphqlgen](https://github.com/Microsoft/cppgraphqlgen) ⭐ 352 | 🐛 17 | 🌐 C++ | 📅 2026-09-15 - C++ GraphQL schema service generator.
* [agoo-c](https://github.com/ohler55/agoo-c) ⭐ 154 | 🐛 3 | 🌐 C | 📅 2020-12-16 - High-performance GraphQL server written in C with published benchmarks.
* [CaffQL](https://github.com/caffeinetv/CaffQL) ⭐ 29 | 🐛 3 | 🌐 C++ | 📅 2020-03-31 - Generates C++ client types and request/response serialization from a GraphQL introspection query.

<a name="go" />

### Go

* [gqlgen](https://github.com/99designs/gqlgen) ⭐ 10,775 | 🐛 456 | 🌐 Go | 📅 2026-12-03 - Go generate-based GraphQL server library.
* [GraphQL](https://github.com/graphql-go/graphql) ⭐ 10,145 | 🐛 247 | 🌐 Go | 📅 2026-06-23 - Implementation of GraphQL for Go that follows graphql-js.
* [graphql-go](https://github.com/graph-gophers/graphql-go) ⭐ 4,751 | 🐛 23 | 🌐 Go | 📅 2026-12-02 - GraphQL server with a focus on ease of use.
* [graphjin](https://github.com/dosco/graphjin) ⭐ 3,256 | 🐛 19 | 🌐 Go | 📅 2026-12-03 - Instant GraphQL-to-SQL compiler for building APIs quickly.
* [graphql-go-tools](https://github.com/wundergraph/graphql-go-tools) ⭐ 841 | 🐛 49 | 🌐 Go | 📅 2026-12-03 - GraphQL router and API gateway framework written in Go, focused on correctness, extensibility, and performance.
* [grpc-graphql-gateway](https://github.com/ysugimoto/grpc-graphql-gateway) ⭐ 426 | 🐛 17 | 🌐 Go | 📅 2025-06-04 - Protoc plugin that generates GraphQL execution code from Protocol Buffers.
  <a name="go-example" />
* [graphql-relay-go](https://github.com/graphql-go/relay) ⭐ 423 | 🐛 8 | 🌐 Go | 📅 2020-12-09 - A Go/Golang library to help construct a server supporting react-relay.
* [Thunder](https://github.com/Protocol-Lattice/thunder) ⭐ 123 | 🐛 0 | 🌐 Go | 📅 2025-12-05 - Scalable microservices framework powered by Go, gRPC-Gateway, Prisma, and Kubernetes that exposes REST, gRPC, and GraphQL.
* [gql](https://github.com/kadirpekel/gql) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-05-11 - Code-first schema builder based on the reference Go implementation.

#### Go Examples

* [golang-relay-starter-kit](https://github.com/sogko/golang-relay-starter-kit) ⭐ 138 | 🐛 4 | 🌐 Go | 📅 2016-08-03 - Barebones starting point for a Relay application with Golang GraphQL server.
* [todomvc-relay-go](https://github.com/sogko/todomvc-relay-go) ⭐ 65 | 🐛 3 | 🌐 JavaScript | 📅 2016-08-03 - Port of the React/Relay TodoMVC app, driven by a Golang GraphQL backend.
* [go-graphql-subscription-example](https://github.com/ccamel/go-graphql-subscription-example) ⭐ 48 | 🐛 12 | 🌐 Go | 📅 2026-07-09 - A GraphQL schema and server that demonstrates GraphQL [subscriptions](https://github.com/apollographql/subscriptions-transport-ws/blob/v0.9.4/PROTOCOL.md) ⚠️ Archived over WebSocket to consume [Apache Kafka](https://kafka.apache.org/) messages.
* [Go Backend Tutorial](https://hasura.io/learn/graphql/backend-stack/languages/go/) - A tutorial showing how to make a Go GraphQL server and client using code generation.

<a name="scala" />

### Scala

* [sangria](https://github.com/sangria-graphql/sangria) ⭐ 1,962 | 🐛 74 | 🌐 Scala | 📅 2026-11-21 - Scala GraphQL server implementation.
* [caliban](https://github.com/ghostdogpr/caliban) ⭐ 993 | 🐛 23 | 🌐 Scala | 📅 2026-11-28 - Purely functional library for creating GraphQL backends in Scala.
* [sangria-relay](https://github.com/sangria-graphql/sangria-relay) ⭐ 91 | 🐛 10 | 🌐 Scala | 📅 2026-11-07 - Sangria Relay Support.

<a name="scala-example" />

#### Scala Examples

* [sangria-akka-http-example](https://github.com/sangria-graphql/sangria-akka-http-example) ⭐ 240 | 🐛 3 | 🌐 Scala | 📅 2026-11-01 - An example GraphQL server written with akka-http and [sangria](https://sangria-graphql.github.io/).
* [sangria-playground](https://github.com/sangria-graphql/sangria-playground) ⭐ 87 | 🐛 10 | 🌐 JavaScript | 📅 2025-04-13 - An example of GraphQL server written with Play and sangria.

<a name="dotnet" />

### .NET

* [graphql-dotnet](https://github.com/graphql-dotnet/graphql-dotnet) ⭐ 5,983 | 🐛 114 | 🌐 C# | 📅 2026-12-01 - GraphQL for .NET.
* [Hot Chocolate](https://github.com/ChilliCream/graphql-platform) ⭐ 5,773 | 🐛 449 | 🌐 C# | 📅 2026-12-03 - .NET GraphQL platform containing the Hot Chocolate server, Strawberry Shake client, and Nitro IDE.
* [graphql-net](https://github.com/chkimes/graphql-net) ⭐ 881 | 🐛 43 | 🌐 C# | 📅 2022-06-22 - GraphQL to IQueryable for .NET.
* [EntityGraphQL](https://github.com/EntityGraphQL/EntityGraphQL) ⭐ 463 | 🐛 13 | 🌐 C# | 📅 2026-12-02 - Library for building a GraphQL API on top of a data model with support for multiple data sources.
* [ZeroQL](https://github.com/byme8/ZeroQL) ⭐ 322 | 🐛 14 | 🌐 C# | 📅 2026-08-04 - Type-safe GraphQL client with a LINQ-like interface for C#.
* [Snowflaqe](https://github.com/Zaid-Ajaj/Snowflaqe) ⭐ 161 | 🐛 22 | 🌐 F# | 📅 2024-10-10 - Type-safe GraphQL code generator for F# and Fable.

<a name="net-example" />

#### .NET Examples

* [.NET backend tutorial](https://hasura.io/learn/graphql/backend-stack/languages/dotnet/) - A tutorial creating a GraphQL server and client with .NET.

<a name="elixir" />

### Elixir

* [absinthe-graphql](https://github.com/absinthe-graphql/absinthe) ⭐ 4,404 | 🐛 53 | 🌐 Elixir | 📅 2026-12-02 - Fully Featured Elixir GraphQL Library.
* [graphql-elixir](https://github.com/graphql-elixir/graphql) ⚠️ Archived - GraphQL Elixir. (No longer maintained)
* [plug\_graphql](https://github.com/graphql-elixir/plug_graphql) ⚠️ Archived - Plug integration for GraphQL Elixir.
* [GraphQL](https://github.com/asonge/graphql) ⭐ 87 | 🐛 1 | 🌐 Elixir | 📅 2015-07-12 - Elixir GraphQL parser.
* [graphql\_relay](https://github.com/graphql-elixir/graphql_relay) ⭐ 37 | 🐛 4 | 🌐 Elixir | 📅 2018-07-11 - Relay helpers for GraphQL Elixir.
* [plot](https://github.com/peburrows/plot) ⭐ 32 | 🐛 1 | 🌐 Elixir | 📅 2015-12-11 - GraphQL parser and resolver for Elixir.
* [graphql\_parser](https://github.com/graphql-elixir/graphql_parser) ⭐ 24 | 🐛 3 | 🌐 Elixir | 📅 2023-07-02 - Elixir bindings for libgraphqlparser.

<a name="elixir-example" />

#### Elixir Examples

* [hello\_graphql\_phoenix](https://github.com/graphql-elixir/hello_graphql_phoenix) ⭐ 100 | 🐛 8 | 🌐 Elixir | 📅 2016-09-18 - Examples of GraphQL Elixir Plug endpoints mounted in Phoenix.

<a name="haskell" />

### Haskell

* [morpheus-graphql](https://github.com/morpheusgraphql/morpheus-graphql) ⭐ 414 | 🐛 19 | 🌐 Haskell | 📅 2026-06-15 - Haskell GraphQL Api, Client and Tools.
* [graphql-haskell](https://github.com/jdnavarro/graphql-haskell) ⭐ 169 | 🐛 6 | 🌐 Haskell | 📅 2019-06-11 - GraphQL AST and parser for Haskell.

<a name="sql" />

### SQL

* [Hasura](https://github.com/hasura/graphql-engine) ⭐ 32,126 | 🐛 2,356 | 🌐 TypeScript | 📅 2026-12-03 - Provides instant real-time GraphQL APIs over new or existing PostgreSQL databases.
* [PostGraphile](https://github.com/graphile/crystal) ⭐ 12,941 | 🐛 176 | 🌐 TypeScript | 📅 2026-12-02 - Extensible, plugin-based tooling for building high-performance GraphQL APIs from PostgreSQL schemas.
* [GraphpostgresQL](https://github.com/solidsnack/GraphpostgresQL) ⭐ 1,085 | 🐛 2 | 🌐 PLpgSQL | 📅 2017-03-30 - GraphQL for Postgres.
* [sql-to-graphql](https://github.com/rexxars/sql-to-graphql) ⭐ 589 | 🐛 24 | 🌐 JavaScript | 📅 2019-01-11 - Generate a GraphQL API based on your SQL database structure.

<a name="lua" />

### Lua

* [graphql-lua](https://github.com/bjornbytes/graphql-lua) ⭐ 190 | 🐛 4 | 🌐 Lua | 📅 2023-03-13 - GraphQL for Lua.

<a name="elm" />

### Elm

* [elm-graphql](https://github.com/dillonkearns/elm-graphql) ⭐ 790 | 🐛 39 | 🌐 Elm | 📅 2026-11-23 - GraphQL for Elm.

<a name="clojure" />

### Clojure

* [Lacinia](https://github.com/walmartlabs/lacinia) ⭐ 1,862 | 🐛 10 | 🌐 Clojure | 📅 2026-11-23 - GraphQL implementation in pure Clojure.
* [graphql-clj](https://github.com/tendant/graphql-clj) ⚠️ Archived - A Clojure library designed to provide GraphQL implementation.
* [graphql-query](https://github.com/district0x/graphql-query) ⭐ 75 | 🐛 6 | 🌐 Clojure | 📅 2024-03-14 - Clojure(Script) GraphQL query generation.

<a name="clojure-example" />

#### Clojure Examples

* [Clojure Game Geek](https://github.com/walmartlabs/clojure-game-geek) ⭐ 47 | 🐛 1 | 🌐 Clojure | 📅 2023-01-17 - Example code for the Lacinia GraphQL framework tutorial.

<a name="swift" />

### Swift

* [GraphQL](https://github.com/GraphQLSwift/GraphQL) ⭐ 959 | 🐛 7 | 🌐 Swift | 📅 2026-11-15 - The Swift implementation for GraphQL.

<a name="ocaml" />

### OCaml

* [ocaml-graphql-server](https://github.com/andreas/ocaml-graphql-server) ⭐ 618 | 🐛 36 | 🌐 OCaml | 📅 2024-03-03 - GraphQL servers in OCaml.

<a name="android" />

### Android

* [apollo-kotlin](https://github.com/apollographql/apollo-kotlin) ⭐ 3,974 | 🐛 111 | 🌐 Kotlin | 📅 2026-11-24 - A strongly typed, caching GraphQL client for the JVM, Android, and Kotlin Multiplatform.

<a name="android-example" />

#### Android Examples

* [apollo-frontpage-android-app](https://github.com/rnitame/apollo-frontpage-android-app) ⭐ 1 | 🐛 2 | 🌐 Kotlin | 📅 2019-11-18 - 📄 Apollo "hello world" app, for Android.

<a name="ios" />

### iOS

* [apollo-ios](https://github.com/apollographql/apollo-ios) ⭐ 4,042 | 🐛 90 | 🌐 Swift | 📅 2026-12-01 - 📱 A strongly-typed, caching GraphQL client for iOS, written in Swift.
* [Graphaello](https://github.com/nerdsupremacist/Graphaello) ⭐ 497 | 🐛 19 | 🌐 Swift | 📅 2022-06-27 - Type Safe GraphQL directly from SwiftUI.
* [Baton](https://github.com/shergin/baton) ⭐ 65 | 🐛 13 | 🌐 Kotlin | 📅 2026-11-30 - Relay-style GraphQL client for SwiftUI and Jetpack Compose, with a fragment beside each view and a normalized store the UI observes.
* [ApolloDeveloperKit](https://github.com/manicmaniac/ApolloDeveloperKit) ⚠️ Archived - Apollo Client developer tools bridge for Apollo iOS.

<a name="ios-example" />

#### iOS Examples

* [frontpage-ios-app](https://github.com/apollographql/frontpage-ios-app) ⚠️ Archived - 📄 Apollo "hello world" app, for iOS.

<a name="clojurescript" />

### ClojureScript

* [re-graph](https://github.com/oliyh/re-graph) ⭐ 466 | 🐛 14 | 🌐 Clojure | 📅 2026-06-24 - A GraphQL client for ClojureScript with bindings for re-frame applications.

<a name="reasonml" />

### ReasonML

* [reason-apollo](https://github.com/apollographql/reason-apollo) ⚠️ Archived - ReasonML binding for Apollo Client.
* [reason-urql](https://github.com/teamwalnut/rescript-urql) ⭐ 240 | 🐛 12 | 🌐 ReScript | 📅 2026-11-18 - ReasonML binding for urql Client.
* [ReasonQL](https://github.com/sainthkh/reasonql) ⭐ 96 | 🐛 10 | 🌐 JavaScript | 📅 2022-12-22 - Type-safe and simple GraphQL Client for ReasonML developers.

<a name="dart" />

### Dart

* [graphql-flutter](https://github.com/zino-hofmann/graphql-flutter) ⭐ 3,266 | 🐛 171 | 🌐 Dart | 📅 2026-09-19 - A GraphQL client for Flutter.
* [Artemis](https://github.com/comigor/artemis) ⚠️ Archived - A GraphQL type and query generator for Dart/Flutter.

<a name="rust" />

### Rust

* [juniper](https://github.com/graphql-rust/juniper) ⭐ 5,975 | 🐛 63 | 🌐 Rust | 📅 2026-11-27 - GraphQL server library for Rust.
* [async-graphql](https://github.com/async-graphql/async-graphql) ⭐ 3,690 | 🐛 259 | 🌐 Rust | 📅 2026-04-21 - High-performance server-side library that supports all GraphQL specifications.
* [graphql-client](https://github.com/graphql-rust/graphql-client) ⭐ 1,270 | 🐛 113 | 🌐 Rust | 📅 2026-12-01 - GraphQL client library for Rust with WebAssembly support.
* [graphql-parser](https://github.com/graphql-rust/graphql-parser) ⭐ 371 | 🐛 25 | 🌐 Rust | 📅 2025-01-16 - A parser, formatter and AST for the GraphQL query and schema definition language for Rust.

<a name="rust-example" />

#### Rust Examples

* [Warp GraphQL Juniper](https://graphql-rust.github.io/) - Warp web framework integration example with a Juniper GraphQL server.

<a name="d" />

### D (dlang)

* [graphqld](https://github.com/burner/graphqld) ⭐ 36 | 🐛 6 | 🌐 D | 📅 2026-11-11 - GraphQL server library for D.

<a name="r" />

### R (Rstat)

* [ghql](https://github.com/ropensci/ghql) ⭐ 152 | 🐛 3 | 🌐 R | 📅 2026-11-27 - General purpose GraphQL R client.
* [gqlr](https://github.com/schloerke/gqlr) ⭐ 61 | 🐛 3 | 🌐 JavaScript | 📅 2026-01-12 - R GraphQL Implementation.
* [GraphQL](https://github.com/ropensci/graphql) ⭐ 39 | 🐛 1 | 🌐 C++ | 📅 2025-07-02 - Bindings to the 'libgraphqlparser' C++ library. Parses GraphQL syntax and exports the AST in JSON format.

<a name="julia" />

### Julia

* [Diana.jl](https://github.com/neomatrixcode/Diana.jl) ⭐ 114 | 🐛 7 | 🌐 Julia | 📅 2022-08-16 - A Julia GraphQL client/server implementation.
* [GraphQLClient.jl](https://github.com/DeloitteOptimalReality/GraphQLClient.jl) ⭐ 47 | 🐛 5 | 🌐 Julia | 📅 2023-10-30 - A Julia GraphQL client for seamless integration with a server.

<a name="crystal" />

### Crystal

* [graphql-crystal](https://github.com/ziprandom/graphql-crystal) ⭐ 211 | 🐛 9 | 🌐 Crystal | 📅 2020-07-01 - Library inspired by graphql-ruby, go-graphql, and graphql-parser.
* [GraphQL](https://github.com/graphql-crystal/graphql) ⭐ 139 | 🐛 0 | 🌐 Crystal | 📅 2026-10-09 - Server library for Crystal.
* [crystal-gql](https://github.com/itsezc/crystal-gql) ⭐ 6 | 🐛 0 | 🌐 Crystal | 📅 2021-05-06 - GraphQL client shard inspired by Apollo client.
* [graphql.cr](https://github.com/garymardell/oxide) ⭐ 2 | 🐛 1 | 🌐 Crystal | 📅 2025-12-19 - GraphQL shard.

### Ballerina

* [GraphQL](https://github.com/ballerina-platform/module-ballerina-graphql) ⭐ 143 | 🐛 2 | 🌐 Ballerina | 📅 2026-12-02 - Standard Ballerina library providing GraphQL client and server implementations with built-in subscription support.
* [GraphQL CLI](https://github.com/ballerina-platform/graphql-tools) ⭐ 112 | 🐛 0 | 🌐 Java | 📅 2026-12-02 - A CLI tool to generate Ballerina code from GraphQL schema and GraphQL schema from Ballerina code. It also provides functionality to generate usage-specific GraphQL clients using GraphQL schemas and documents.

#### Ballerina Samples

* [Ballerina GraphQL Examples](https://github.com/ballerina-platform/module-ballerina-graphql/tree/master/examples) ⭐ 143 | 🐛 2 | 🌐 Ballerina | 📅 2026-12-02 - Sample implementations of GraphQL services in Ballerina.
* [Convert Weather REST API to GraphQL API](https://github.com/ThisaruGuruge/weather-rest-api-to-graphql) ⭐ 3 | 🐛 0 | 🌐 Ballerina | 📅 2023-08-17 - Example demonstrating REST API conversion to GraphQL.

<a name="tools" />

## Tools

### Tools - IDEs & Schema Explorers

* [GraphiQL](https://github.com/graphql/graphiql) ⭐ 16,952 | 🐛 407 | 🌐 TypeScript | 📅 2026-12-01 - Reference ecosystem for building browser and IDE tools around GraphQL and the GraphQL language server.
* [GraphQL Voyager](https://github.com/APIs-guru/graphql-voyager) ⭐ 8,179 | 🐛 106 | 🌐 TypeScript | 📅 2026-05-12 - Represent any GraphQL API as an interactive graph.
* [GraphQL Editor](https://github.com/graphql-editor/graphql-editor) ⭐ 6,065 | 🐛 20 | 🌐 TypeScript | 📅 2025-09-10 - Visual Editor & GraphQL IDE.
* [GraphQL Birdseye](https://github.com/Novvum/graphql-birdseye) ⭐ 700 | 🐛 30 | 🌐 TypeScript | 📅 2022-12-10 - View any GraphQL schema as a dynamic and interactive graph.
* [CraftQL](https://github.com/yamafaktory/craftql) ⭐ 112 | 🐛 0 | 🌐 Rust | 📅 2023-05-18 - A CLI tool to visualize GraphQL schemas and to output a graph data structure as a graphviz .dot format.
* [GraphVinci](https://github.com/Comcast/graphvinci) ⭐ 78 | 🐛 5 | 🌐 JavaScript | 📅 2023-04-25 - An interactive schema visualizer for GraphQL APIs.
* [Brangr](https://github.com/networkimprov/brangr) ⭐ 6 | 🐛 0 | 🌐 HTML | 📅 2023-06-04 - A unique, user-friendly data browser/viewer for any GraphQL service, with attractive result layouts.
* [AST Explorer](https://astexplorer.net/) - Select "GraphQL" at the top, explore the GraphQL AST and highlight different parts by clicking in the query.
* [Hackolade](https://studio.hackolade.com/) - Visual GraphQL schema editor that generates Schema Definition Language files and documents existing endpoints with introspection.
* [Smart Formatter - GraphQL Query Formatter](https://smartformatter.com/tools/graphql-query-formatter) - A client-side, browser-only tool to format, beautify, and validate GraphQL queries and schemas instantly.

### Tools - API Clients & Workbenches

* [Bruno](https://github.com/usebruno/bruno) ⭐ 48,710 | 🐛 2,012 | 🌐 JavaScript | 📅 2026-12-02 - Fast, open source API client, which stores collections offline-only in a Git-friendly plain text markup language.
* [Altair GraphQL Client](https://github.com/altair-graphql/altair) ⭐ 5,440 | 🐛 196 | 🌐 TypeScript | 📅 2026-12-01 - A beautiful feature-rich GraphQL Client for all platforms.
* [gqt](https://github.com/eerimoq/gqt) ⭐ 469 | 🐛 2 | 🌐 Python | 📅 2025-06-16 - Build and execute GraphQL queries in the terminal.
* [Escape GraphMan](https://github.com/Escape-Technologies/graphman) ⭐ 252 | 🐛 7 | 🌐 TypeScript | 📅 2026-11-05 - Generate a complete Postman collection from a GraphQL endpoint.
* [Gostman](https://github.com/kunalgoesbyken/gostman) ⭐ 96 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Open source desktop and web API client with a schema browser, query validation, file uploads and subscriptions over WebSocket or server-sent events, plus REST, gRPC and more.
* [Insomnia](https://insomnia.rest/) - A full-featured API client with first-party GraphQL query editor.
* [Postman](https://learning.postman.com/docs/sending-requests/supported-api-frameworks/graphql/) - An HTTP Client that supports editing GraphQL queries.
* [Apollo Sandbox](https://sandbox.apollo.dev/) - The quickest way to navigate and test your GraphQL endpoints.
* [Firecamp - GraphQL Playground](https://firecamp.io/graphql) - The fastest collaborative GraphQL playground.
* [Mongrel](https://www.visorcraft.com/) - Desktop workbench with a GraphQL client, plus HTTP, WebSocket, and gRPC, inside a multi-database GUI.
* [GalleonQL](https://galleonql.com/) - A desktop API client built specifically for GraphQL (macOS, Windows, Linux), pairing an introspected schema browser with an incremental query builder and switchable endpoint profiles.

<a name="tool-testing" />

### Tools - Testing, Prototyping & Mocking

* [schemathesis](https://github.com/schemathesis/schemathesis) ⭐ 3,852 | 🐛 3 | 🌐 Python | 📅 2026-12-02 - Runs arbitrary queries matching a GraphQL schema to find server errors.
* [GraphQL Faker](https://github.com/APIs-guru/graphql-faker) ⭐ 2,708 | 🐛 79 | 🌐 TypeScript | 📅 2023-11-24 - 🎲 Mock or extend your GraphQL API with faked data. No coding required.
* [json-graphql-server](https://github.com/marmelab/json-graphql-server) ⭐ 1,951 | 🐛 5 | 🌐 JavaScript | 📅 2026-10-28 - Get a full fake GraphQL API with zero coding in less than 30 seconds, based on a JSON data file.
* [mockd](https://github.com/getmockd/mockd) ⭐ 157 | 🐛 12 | 🌐 Go | 📅 2026-09-17 - Multi-protocol mock server with GraphQL schema mocking, resolver configuration, and query validation. Also supports HTTP, gRPC, WebSocket, MQTT, and SOAP.
* [supertest-graphql](https://github.com/alexstrat/supertest-graphql) ⭐ 34 | 🐛 12 | 🌐 TypeScript | 📅 2023-01-24 - Extends supertest to easily test a GraphQL endpoint.
* [graphql-to-karate](https://github.com/wbaldoumas/graphql-to-karate) ⭐ 17 | 🐛 3 | 🌐 C# | 📅 2026-11-30 - **Generate Karate API tests** from your GraphQL schemas.
* [MockForge](https://github.com/SaaSy-Solutions/mockforge) ⭐ 15 | 🐛 106 | 🌐 Rust | 📅 2026-12-03 - Open-source mock server that serves a GraphQL API from an SDL schema with generated data, alongside REST, gRPC, WebSocket, and Kafka mocks.
* [Beeceptor](https://beeceptor.com/graphql-mock-server/) - A no-code platform for creating AI-powered **GraphQL Mock Servers** from your schema (SDL) with rules, stateful mocking, mutation/subscription, to speed up development and integration testing.
* [GraphQL Inspector](https://the-guild.dev/graphql/inspector) - A tool to **validate schemas**, compare schema changes, find breaking changes, and check document coverage against a schema.
* [Microcks](https://microcks.io/) - Open source, cloud native tool for API mocking and testing with GraphQL support.
* [Keploy](https://keploy.io/) - Open-source AI Powered API testing tool that generates test cases and **data mocks automatically by recording real API traffic**. Supports GraphQL, REST, and gRPC.
* [Step CI](https://stepci.com) - Open source API **testing and monitoring** with GraphQL support.
* [MockBase](https://mockbase.org) - Hosted mock server for REST, GraphQL, and SOAP with fault injection, stateful mocks, and OpenAPI import.
* [fieldtwin](https://nickgeorgeai.com/fieldtwin) - Local, stateful twin of the Jobber GraphQL API, with its documented query costs, throttling, and webhooks, for testing integrations and AI agents.

<a name="tool-security" />

### Tools - Security

* [InQL Scanner](https://github.com/doyensec/inql) ⭐ 1,819 | 🐛 15 | 🌐 Kotlin | 📅 2026-11-20 - Burp extension for GraphQL security testing.
* [GraphQL Cop](https://github.com/dolevf/graphql-cop) ⭐ 703 | 🐛 4 | 🌐 Python | 📅 2025-11-20 - Security audit utility for GraphQL.
* [graphql-armor](https://github.com/Escape-Technologies/graphql-armor) ⭐ 591 | 🐛 40 | 🌐 TypeScript | 📅 2026-12-03 - An instant security layer for production GraphQL Endpoints.
* [GraphCrawler - The all-in-one GraphQL Security toolkit](https://github.com/gsmith257-cyber/GraphCrawler) ⚠️ Archived - Automated penetration testing toolkit for GraphQL, written in Python.
* [Escape Graphinder - GraphQL Subdomain Enumeration](https://github.com/Escape-Technologies/graphinder) ⭐ 228 | 🐛 6 | 🌐 Python | 📅 2026-11-05 - Blazing fast GraphQL endpoint finder using subdomain enumeration, script analysis, and brute force.
* [GraphQLer](https://github.com/omar2535/GraphQLer) ⭐ 176 | 🐛 34 | 🌐 Python | 📅 2026-11-14 - Dependency-aware dynamic GraphQL testing tool.
* [goctopus](https://github.com/Escape-Technologies/goctopus) ⭐ 135 | 🐛 3 | 🌐 Go | 📅 2026-11-05 - Fast GraphQL discovery and fingerprinting toolbox.
* [GraphQL Intruder](https://github.com/davinerd/gql_intruder) ⭐ 13 | 🐛 3 | 🌐 Python | 📅 2021-01-10 - Plugin-based Python script for performing GraphQL vulnerability assessments.
* [hasura-security](https://github.com/Perufitlife/hasura-security) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-06-21 - Active-probe security auditor for self-hosted Hasura GraphQL Engine that detects open introspection, public-role data leaks, and unauthenticated endpoints.
* [Escape - The GraphQL Security Scanner](https://graphql.security/) - One-click security scan of your GraphQL endpoints. Free, no login required.
* [StackHawk - GraphQL Vulnerability Scanner](https://www.stackhawk.com/blog/automated-graphql-security-testing) - Automated GraphQL security scanning and vulnerability detection.
* [GraphQL Raider](https://portswigger.net/bappstore/4841f0d78a554ca381c65b26d48207e6) - Burp Suite extension for GraphQL security testing.
* [Vulert](https://vulert.com) - Detects vulnerabilities in open source dependencies without accessing code, with support for JavaScript, PHP, Java, Python, and more.

### Tools - Developer Extensions

* [Apollo Client Developer Tools](https://github.com/apollographql/apollo-client-devtools) ⭐ 1,526 | 🐛 53 | 🌐 TypeScript | 📅 2026-12-03 - GraphQL debugging tools for Apollo Client in the Chrome developer console.
* [js-graphql-intellij-plugin](https://github.com/JetBrains/js-graphql-intellij-plugin) ⭐ 898 | 🐛 157 | 🌐 Java | 📅 2026-12-03 - GraphQL language support for IntelliJ IDEA and WebStorm, including Relay.QL tagged templates in JavaScript and TypeScript.
* [ts-graphql-plugin](https://github.com/Quramy/ts-graphql-plugin) ⭐ 757 | 🐛 32 | 🌐 TypeScript | 📅 2026-12-02 - A language service plugin complete and validate GraphQL query in TypeScript template strings.
* [vim-graphql](https://github.com/jparise/vim-graphql) ⭐ 514 | 🐛 0 | 🌐 Vim Script | 📅 2026-11-04 - A Vim plugin that provides GraphQL file detection and syntax highlighting.
* [graphql-autocomplete](https://github.com/nicolaslopezj/atom-graphql-autocomplete) ⭐ 46 | 🐛 15 | 🌐 JavaScript | 📅 2023-03-04 - Autocomplete and lint from a GraphQL endpoint in Atom.
* [Apollo APQ Debugger](https://github.com/rookieInTraining/apq-debugger) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-08 - Reveal full GraphQL queries behind Apollo APQ hashes. Inspect fallback flow and debug Automatic Persisted Queries in DevTools.
* [GraphQL Network Inspector](https://chromewebstore.google.com/detail/graphql-network-inspector/ndlbedplllcgconngcnfmkadhokfaaln) - A simple and clean chrome dev-tools extension for GraphQL network inspection.
* [Apollo GraphQL VSCode Extension](https://marketplace.visualstudio.com/items?itemName=apollographql.vscode-apollo) - Rich editor support for GraphQL client and server development that integrates with the Apollo platform.

### Tools - Docs

* [Cortex](https://github.com/cortex-docs/cortex) ⭐ 3,284 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-06 - Generates interactive API documentation and typed SDKs from GraphQL schemas.
* [graphdoc](https://github.com/2fd/graphdoc) ⭐ 1,562 | 🐛 100 | 🌐 TypeScript | 📅 2023-01-31 - Static page generator for documenting GraphQL Schema.
* [spectaql](https://github.com/anvilco/spectaql) ⭐ 1,235 | 🐛 98 | 🌐 JavaScript | 📅 2026-11-13 - Autogenerate static GraphQL API documentation.
* [gqldoc](https://github.com/Code-Hex/gqldoc) ⚠️ Archived - The easiest way to make API documents for GraphQL.
* [graphql-markdown](https://graphql-markdown.dev/) - Flexible documentation for GraphQL powered with Docusaurus.
* [xyd](https://xyd.dev) - Generate GraphQL API docs.

### Tools - API Integration & Transformation

* [openapi-to-graphql](https://github.com/ibm/openapi-to-graphql) ⚠️ Archived - Convert OpenAPI Specification or Swagger definitions to GraphQL interfaces.
* [swagger-to-graphql](https://github.com/yarax/swagger-to-graphql) ⭐ 920 | 🐛 39 | 🌐 TypeScript | 📅 2023-03-01 - GraphQL types builder based on a REST API described in Swagger that supports migrating from REST to GraphQL in five minutes.
* [Blendbase](https://github.com/blendbase/blendbase) ⭐ 26 | 🐛 3 | 🌐 Go | 📅 2022-04-28 - Single open source GraphQL API for connecting CRMs to SaaS applications.
* [Schemato](https://www.schemato.top/graphql-to-typescript) - Browser-only GraphQL SDL converter for generating TypeScript, Zod, Pydantic, Go, Rust, and other typed models.

### Tools - Data Access & ORMs

* [Prisma](https://github.com/prisma/orm) ⭐ 47,817 | 🐛 2,756 | 🌐 TypeScript | 📅 2026-12-03 - Type-safe ORM for Node.js and TypeScript that can serve as the data layer for GraphQL APIs.
* [tuql](https://github.com/bradleyboy/tuql) ⭐ 1,073 | 🐛 15 | 🌐 JavaScript | 📅 2021-06-06 - Automatically create a GraphQL server from any SQLite database.
* [Typetta](https://github.com/twinlogix/typetta) ⭐ 116 | 🐛 31 | 🌐 TypeScript | 📅 2026-11-30 - Node.js ORM written in TypeScript for type lovers and the GraphQL, Node.js, and TypeScript stack.
* [dataloader-codegen](https://github.com/Yelp/dataloader-codegen) ⭐ 115 | 🐛 44 | 🌐 JavaScript | 📅 2026-04-02 - An opinionated JavaScript library for automatically generating predictable, type safe DataLoaders over a set of resources (e.g. HTTP endpoints).

### Tools - Low-Code & App Builders

* [amplication](https://github.com/amplication/amplication) ⭐ 16,003 | 🐛 666 | 🌐 TypeScript | 📅 2026-06-30 - Platform for defining golden paths and generating standardized backend services, including GraphQL APIs through plugins.
* [Retool](https://retool.com/) - Internal tools builder on top of GraphQL APIs with a GraphQL IDE and schema explorer.
* [DronaHQ](https://www.dronahq.com/) - Build internal tools, dashboards, and admin panels on top of GraphQL data in minutes.
* [Dynaboard](https://dynaboard.com) - Generate low-code web apps from any GraphQL API using AI.

### Tools - Performance & Query Utilities

* [apollo-tracing](https://github.com/apollographql/apollo-tracing) ⚠️ Archived - GraphQL extension that enables you to easily get resolver-level performance information as part of a GraphQL response.
* [gqlhash](https://github.com/romshark/gqlhash) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2026-08-06 - Lightning fast query hasher that ignores formatting diffs and comments and supports multiple hashing functions. <a name="databases--data-platforms" />

## Databases & Data Platforms

* [Cube](https://github.com/cube-js/cube) ⭐ 21,338 | 🐛 1,268 | 🌐 Rust | 📅 2026-12-03 - Open-source semantic layer for AI, BI, and embedded analytics with GraphQL, SQL, and REST APIs.
* [Weaviate](https://github.com/weaviate/weaviate) ⭐ 16,982 | 🐛 919 | 🌐 Go | 📅 2026-12-03 - Open-source vector database combining vector search, structured filtering, and a GraphQL interface.
* [TerminusDB](https://github.com/terminusdb/terminusdb) ⭐ 3,501 | 🐛 7 | 🌐 Prolog | 📅 2026-12-03 - Open-source knowledge graph database with git-like version control and a built-in GraphQL API.
* [Dgraph](https://dgraph.io/) - Scalable, distributed, low-latency, high-throughput graph database with GraphQL as the query language.
* [ArangoDB](https://arangodb.com/) - Native multi-model database with GraphQL support through Foxx microservices.

<a name="services" />

## Services

### GraphQL Platforms & Backends

* [AWS AppSync](https://aws.amazon.com/appsync/) - Scalable managed GraphQL service with subscriptions for building real-time and offline-first apps.
* [Nhost](https://nhost.io/) - Open source backend with a GraphQL API over PostgreSQL, plus auth, storage and functions.
* [Grafbase](https://grafbase.com) - Instant GraphQL APIs for any data source.
* [Graphweaver](https://graphweaver.com/) - Turn multiple datasources into a single GraphQL API.

### API Management, Delivery & Observability

* [Moesif API Analytics](https://www.moesif.com/features/graphql-analytics) - GraphQL analytics and monitoring service for identifying functional and performance issues.
* [Stellate](https://stellate.co/) - GraphQL edge platform for caching, observability, and API security, formerly known as GraphCDN.
* [GraphPilot](https://graphpilot.io/) - Managed GraphQL edge cache on Fastly's network that derives caching and invalidation from the schema and purges cached responses when a mutation returns a changed object.

### Data APIs & Gateways

* [Stargate](https://stargate.io/docs/latest/quickstart/qs-graphql-cql-first.html) - Open-source data gateway that generates GraphQL APIs for Apache Cassandra and DataStax Enterprise tables.
* [Vedika](https://vedika.io) - Vedic astrology AI API with GraphQL support for horoscopes, birth charts, kundali matching, and 108+ endpoints.
* [Codex](https://www.codex.io) - GraphQL API for real-time and historical on-chain data, including token prices, charts, and holders across 90+ networks.

### Commerce

* [Saleor](https://github.com/saleor/saleor/) ⭐ 23,630 | 🐛 323 | 🌐 Python | 📅 2026-12-03 - High-performance, composable headless commerce API built with GraphQL.
* [Unchained Engine](https://github.com/unchainedshop/unchained) ⭐ 205 | 🐛 56 | 🌐 TypeScript | 📅 2026-12-02 - GraphQL-first open-source headless e-commerce framework for Node.js.

### CMS

* [DatoCMS](https://www.datocms.com/) - Headless content management system with a CDN-backed GraphQL Content Delivery API.
* [Apito](https://apito.io/) - Cloud-based headless CMS with GraphQL APIs, a CDN, webhooks, collaboration, revisions, and cloud functions.
* [Hygraph](https://hygraph.com/) - Federated content platform for composing and delivering content through GraphQL APIs.
* [Cosmic](https://www.cosmicjs.com/) - GraphQL-powered Headless CMS and API toolkit.

<a name="tutorials" />

## Tutorials

* [learning-graphql](https://github.com/mugli/learning-graphql) ⚠️ Archived - An attempt to learn GraphQL.
* [How to GraphQL](https://www.howtographql.com) - Fullstack Tutorial Website with Tracks for all Major Frameworks & Languages including React, Apollo, Relay, JavaScript, Ruby, Java, Elixir and many more.
* [Apollo Tutorials](https://www.apollographql.com/tutorials/) - Apollo's free interactive learning platform.
* [GraphQL Roadmap](https://roadmap.sh/graphql) - Step by step guide to learn GraphQL.
* [OWASP GraphQL Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) - Comprehensive guide for securing GraphQL endpoints and preventing vulnerabilities.

<a name="book" />

## Books

* [The GraphQL Guide](https://graphql.guide) - Comprehensive GraphQL learning guide.
* [Craft GraphQL APIs in Elixir with Absinthe](https://pragprog.com/book/wwgraphql/craft-graphql-apis-in-elixir-with-absinthe) - Guide to building GraphQL APIs in Elixir.
* [The Road to GraphQL](https://www.roadtographql.com/) - Full-stack GraphQL tutorial and learning resource.
* [Practical GraphQL](https://leanpub.com/book-graphql) - Practical guide to implementing GraphQL applications.
* [Production Ready GraphQL](https://book.productionreadygraphql.com) - Best practices for production GraphQL systems.
* [Full Stack GraphQL Applications](https://www.manning.com/books/fullstack-graphql-applications) - Complete guide to full-stack GraphQL development.

<a name="video" />

## Videos

* [GraphQL: The Documentary](https://www.youtube.com/watch?v=783ccP__No8) - Documentary on the history and development of GraphQL.
* [Zero to GraphQL in 30 Minutes](https://www.youtube.com/embed/UBGzsb2UkeY) - Quick introduction to GraphQL fundamentals.
* [Data fetching for React applications at Facebook](https://www.youtube.com/watch?v=9sc8Pyc51uU) - Talk on data fetching patterns for React.
* [React Native & Relay: Bringing Modern Web Techniques to Mobile](https://www.youtube.com/watch?v=X6YbAKiLCLU) - Presentation on React Native and Relay integration.
* [Exploring GraphQL](https://www.youtube.com/watch?v=WQLzZf34FJ8) - Overview of GraphQL concepts and capabilities.
* [Creating a GraphQL Server](https://www.youtube.com/watch?v=gY48GW87Feo) - Tutorial on building a GraphQL server.
* [GraphQL at The Financial Times](https://www.youtube.com/watch?v=S0s935RKKB4) - Case study of GraphQL adoption at the Financial Times.
* [Relay: An Application Framework For React](https://www.youtube.com/watch?v=IrgHurBjQbg) - Introduction to the Relay framework for React applications.
* [Building and Deploying Relay with Facebook](https://www.youtube.com/watch?t=643\&v=Pxdgu2XIAAg) - Guide to building and deploying Relay applications.
* [Introduction to GraphQL](https://vimeo.com/144817545) - Introductory talk on GraphQL.
* [Exploring GraphQL@Scale](https://www.youtube.com/watch?v=_9RgHXqH8J0) - Strategies for scaling GraphQL APIs.
* [What's Next for Phoenix by Chris McCord](https://www.youtube.com/watch?v=IMUpYOc9z3c\&feature=youtu.be) - Future directions of the Phoenix web framework.
* [GraphQL with Nick Schrock](https://www.youtube.com/watch?v=Ed6oJXKt3-M) - Discussion about GraphQL development.
* [Build a GraphQL server for Node.js using PostgreSQL/MySQL](https://www.youtube.com/watch?v=DNPVqK_woRQ) - Tutorial on building GraphQL servers with Node.js.
* [GraphQL server tutorial for Node.js with SQL, MongoDB and REST](https://www.youtube.com/watch?v=PHabPhgRUuU) - Comprehensive GraphQL server tutorial.
* [JavaScript Air Episode 023: Transitioning from REST to GraphQL](https://www.youtube.com/watch?v=ENqDNIp1Nd8) - Podcast episode on REST to GraphQL migration.
* [GraphQL Future at react-europe 2016](https://www.youtube.com/watch?v=ViXL0YQnioU) - Conference talk on the future of GraphQL.
* [GraphQL at Facebook at react-europe 2016](https://www.youtube.com/watch?v=etax3aEe2dA) - Facebook's perspective on GraphQL usage.
* [Building native mobile apps with GraphQL at react-europe 2016](https://www.youtube.com/watch?v=z5rz3saDPJ8) - Mobile development with GraphQL.
* [Build a GraphQL Server](https://www.youtube.com/watch?v=PEcJxkylcRM\&list=PLillGF-RfqbYZty73_PHBqKRDnv7ikh68) - Video series on GraphQL server development.
* [GraphQL Tutorial](https://www.youtube.com/watch?v=Y0lDGjwRYKw\&list=PL4cUxeGkcC9iK6Qhn-QLcXCXPQUov1U7f) - Complete GraphQL tutorial series.
* [Five years of GraphQL](https://www.youtube.com/watch?v=s8meG38iZAM) - Retrospective on five years of GraphQL.
* [GraphQL is for Everyone by Moon Highway](https://moonhighway.teachable.com/p/graphql-is-for-everyone) - Beginner-friendly GraphQL course.

<a name="podcast" />

## Podcasts

* [GraphQL.FM](https://podcasters.spotify.com/pod/show/graphqlfm) - Podcast series on GraphQL development and best practices.

<a name="style-guide" />

## Style Guides

* [Shopify GraphQL Design Tutorial](https://github.com/Shopify/graphql-design-tutorial) ⭐ 2,457 | 🐛 5 | 📅 2025-01-23 - This tutorial was originally created by Shopify for internal purposes. It's based on lessons learned from creating and evolving production schemas at Shopify over almost 3 years.
* [GitLab GraphQL API Style Guide](https://docs.gitlab.com/ee/development/api_graphql_styleguide.html) - This document outlines the style guide for the GitLab GraphQL API.
* [Yelp GraphQL Guidelines](https://yelp.github.io/graphql-guidelines/) - This repo contains documentation and guidelines for a standardized and mostly reasonable approach to GraphQL (at Yelp).
* [Principled GraphQL](https://principledgraphql.com/) - Apollo's 10 GraphQL Principles, broken out into three categories, in a format inspired by the Twelve Factor App.

<a name="blogs" />

## Blogs

* [Official GraphQL blog](https://graphql.org/blog/) - News and technical articles from the GraphQL project.
* [Building Apollo](https://www.apollographql.com/blog/) - Product updates and engineering articles from Apollo GraphQL.
* [The Guild blog](https://medium.com/the-guild) - Articles from The Guild about GraphQL tools and practices.
* [Production Ready GraphQL blog](https://productionreadygraphql.com) - Guidance for designing and operating production GraphQL systems.

<a name="security-blog" />

### Blogs - Security

* [Escape - The GraphQL Security Blog](https://escape.tech/blog/) - Learn about GraphQL security, performance, testing and building production-ready APIs with the latest tools and best practices of the GraphQL ecosystem.

<a name="post" />

## Posts

### Posts - General

* [Using DataLoader to batch GraphQL requests](https://medium.com/@gajus/using-dataloader-to-batch-requests-c345f4b23433) - Guide to batching and caching data access with DataLoader.
* [Introducing Relay and GraphQL](https://legacy.reactjs.org/blog/2015/02/20/introducing-relay-and-graphql.html) - Original announcement introducing Relay and GraphQL.
* [GraphQL Introduction](https://legacy.reactjs.org/blog/2015/05/01/graphql-introduction.html) - Early overview of GraphQL's design and query model.
* [Unofficial Relay FAQ](https://gist.github.com/wincent/598fa75e22bdfa44cf47) - Community answers to common questions about Relay.
* [Your First GraphQL Server](https://medium.com/the-graphqlhub/your-first-graphql-server-3c766ab4f0a2) - Tutorial for creating a basic GraphQL server.
* [GraphQL Overview - Getting Started with GraphQL and Node.js](https://blog.risingstack.com/graphql-overview-getting-started-with-graphql-and-nodejs/) - Introduction to building GraphQL APIs with Node.js.
* [4 Reasons you should try out GraphQL](https://www.freecodecamp.org/news/introduction-to-graphql-1d8011b80159) - Introduction to GraphQL and its benefits over REST APIs.
* [Moving from REST to GraphQL](https://medium.com/@frikille/moving-from-rest-to-graphql-e3650b6f5247) - Account of migrating an API from REST to GraphQL.
* [Writing a Basic API with GraphQL](http://davidandsuzi.com/writing-a-basic-api-with-graphql/) - Tutorial for implementing a basic GraphQL API.
* [Building a GraphQL Server with Node.js and SQL](https://www.reindex.io/blog/building-a-graphql-server-with-node-js-and-sql/) - Tutorial for connecting a Node.js GraphQL server to SQL.
* [GraphQL at The Financial Times](https://www.slideshare.net/LondonReact/graph-ql) - Presentation about GraphQL adoption at the Financial Times.
* [From REST to GraphQL](https://jacobwgillespie.com/2015-10-09-from-rest-to-graphql) - Comparison of GraphQL's data model with REST APIs.
* [GraphQL: A data query language](https://graphql.org/blog/graphql-a-query-language/) - Original announcement explaining GraphQL's purpose and design.
* [Subscriptions in GraphQL and Relay](https://graphql.org/blog/subscriptions-in-graphql-and-relay/) - Introduction to real-time GraphQL subscriptions with Relay.
* [Relay 101: Building A Hacker News Client](https://medium.com/@clayallsopp/relay-101-building-a-hacker-news-client-bb8b2bdc76e6) - Tutorial for building a Hacker News client with Relay.
* [GraphQL Schema Reference](https://graphql.org/learn/schema/) - Official documentation explaining GraphQL schema definition language and shorthand notation.
* [The GitHub GraphQL API](https://githubengineering.com/the-github-graphql-api/) - Introduction to the design of GitHub's GraphQL API.
* [GitHub GraphQL API React Example](https://medium.com/@katopz/github-graphql-api-react-example-eace824d7b61) - Tutorial for consuming GitHub's GraphQL API from React.
* [Testing a GraphQL Server using Jest](https://medium.com/entria/testing-a-graphql-server-using-jest-4e00d0e4980e) - Guide to testing GraphQL queries and mutations with Jest.
* [Mock your GraphQL server realistically with faker.js](https://dev.to/yvonnickfrin/mock-your-graphql-server-realistically-with-faker-js-25oo) - Tutorial for generating realistic mock GraphQL data with Faker.
* [Create an infinite loading list with React and GraphQL](https://dev.to/yvonnickfrin/create-an-infinite-loading-list-with-react-and-graphql-19hh) - Tutorial for cursor-based pagination with React and GraphQL.
* [REST vs GraphQL](https://www.moesif.com/blog/technical/graphql/REST-vs-GraphQL-APIs-the-good-the-bad-the-ugly/) - Comparison of REST and GraphQL API tradeoffs.
* [Build a GraphQL API with Siler on top of Swoole](https://openswoole.com/article/Build-a-GraphQL-API-on-top-of-Swoole) - Tutorial for building a PHP GraphQL API with Siler and Swoole.
* [Fluent GraphQL clients: how to write queries like a boss](https://hasura.io/blog/fluent-graphql-clients-how-to-write-queries-like-a-boss/) - Survey of fluent GraphQL client libraries across several languages.
* [Level up your serverless game with a GraphQL data-as-a-service layer](https://hasura.io/blog/level-up-your-serverless-game-with-a-graphql-data-as-a-service-layer/) - Guide to using GraphQL as a data layer for serverless applications.
* [A deep-dive into Relay, the friendly & opinionated GraphQL client](https://hasura.io/blog/deep-dive-into-relay-graphql-client/) - Detailed introduction to Relay's architecture and data-fetching model.
* [Make Your GraphQL API Easier to Adopt Through Components](https://hackernoon.com/make-your-graphql-api-easier-to-adopt-through-components-74b022f195c1) - Guide to packaging GraphQL schemas and resolvers as reusable components.
* [GraphQL Subscriptions with Apache Kafka in Ballerina](https://medium.com/ballerina-techblog/graphql-subscriptions-with-apache-kafka-in-ballerina-b3c296d333cd) - Tutorial for streaming Kafka messages through Ballerina GraphQL subscriptions.

### Posts - Security

* [9 GraphQL Security Best Practices](https://escape.tech/blog/9-graphql-security-best-practices/) - Practical measures for protecting GraphQL APIs from common attacks.
* [Discovering GraphQL Endpoints and SQLi Vulnerabilities](https://medium.com/@localh0t/discovering-graphql-endpoints-and-sqli-vulnerabilities-5d39f26cea2e) - Walkthrough of GraphQL endpoint discovery and SQL injection testing.
* [Securing GraphQL API](https://lab.wallarm.com/securing-graphql-api/) - Overview of common GraphQL security risks and mitigations.
* [Security Points to Consider Before Implementing GraphQL](https://nordicapis.com/security-points-to-consider-before-implementing-graphql/) - Security considerations for teams adopting GraphQL.
* [Authorization Patterns in GraphQL](https://www.osohq.com/post/graphql-authorization) - Comparison of authorization patterns for GraphQL APIs.
* [Implementing GraphQL RBAC Authorization: A Practical Guide](https://www.permit.io/blog/implementing-graphql-authorization) - Guide to implementing role-based access control in GraphQL APIs.
* [How to implement viewerCanSee in GraphQL](https://medium.com/entria/how-to-implement-viewercansee-in-graphql-78cc48de7464) - Guide to exposing field visibility through a GraphQL schema.
* [Preventing traversal attacks on your GraphQL API](https://blog.morethancode.dev/preventing-traversal-attacks-in-your-graphql-api/) - Techniques for limiting maliciously deep GraphQL queries.
* [Authentication and Authorization for GraphQL APIs](https://www.moesif.com/blog/technical/api-design/Steps-to-Building-Authentication-and-Authorization-For-GraphQL-APIs/) - Guide to authentication and authorization patterns for GraphQL APIs.
* [Undocumented: keeping parts of your GraphQL schema hidden from introspection](https://www.useanvil.com/blog/engineering/undocumented-directive/) - Guide to hiding selected schema elements from GraphQL introspection.
* [How to Test your GraphQL Endpoints](https://escape.tech/blog/8-most-common-graphql-vulnerabilities/) - Overview of common GraphQL vulnerabilities and how to test for them.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-03._
