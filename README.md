# TFG back end

![Server](https://img.shields.io/badge/Server-2da44e?style=flat-square)
![University project](https://img.shields.io/badge/University_project-6e7781?style=flat-square)
![No longer maintained](https://img.shields.io/badge/No_longer_maintained-6e7781?style=flat-square)
![2021](https://img.shields.io/badge/2021-6e7781?style=flat-square)

The GraphQL API behind a social platform for TV series, built as a final degree project (TFG). It stores users and their activity, and gets series data from The Movie Database.

> [!NOTE]
> This project is no longer maintained. The last commit is from July 2021.

## What it does

- Registers and logs in users with a username or email and a password, and returns a token.
- Searches series and returns details, cast, recommendations, genres, trending, popular, top rated and airing today, all from TMDB and in a language the client chooses.
- Manages user lists of series and episodes, public or private.
- Stores ratings, comments with a spoiler flag, and reactions.
- Handles following users, user profiles, streaming platforms, and private conversations with a subscription for new messages.

## How it was built

| Layer | Choice |
| --- | --- |
| Server | Node.js, Apollo Server 2 |
| API | GraphQL queries, mutations and subscriptions |
| Database | MongoDB with Mongoose |
| Auth | `bcrypt` password hashes and JSON Web Tokens |
| Series data | The Movie Database (TMDB) API |

The schema is split by feature. Each feature has its own type definitions, query and mutation definitions, and resolvers, and they are merged in `src/graphql`. Subscriptions run on the `/pubsub` path, and the WebSocket connection is rejected unless it carries a valid token.

```
src/graphql/typeDefs/   types, queries and mutations per feature
src/graphql/resolvers/  resolvers per feature
src/models/             Mongoose models
src/lib/                TMDB client
src/utils/              config, auth context, database
```

## Run it locally

Create a `.env` file with these variable names: `PORT`, `MONGODB_URI`, `JWT_SECRET`, `TMDB_API_KEY`.

```bash
npm install
npm run dev
```

## Related

- [tfg-front-end](https://github.com/jonathanfernandezfm/tfg-front-end): the web client for this API.
- [seasons-app](https://github.com/jonathanfernandezfm/seasons-app) and [seasons-api](https://github.com/jonathanfernandezfm/seasons-api): an earlier take on the same idea, from 2020.
