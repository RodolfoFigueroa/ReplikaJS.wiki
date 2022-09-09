## Environment variables

Create a file named `.env` in the root folder of the application with the following format:
```
CLIENT_ID="<Your application's client ID>"
DATABASE_URL="<Your postgres database's URL>"
TOKEN="<Your bot's token>"
```

If you are hosting the database locally on the default postgres port (`5432`), the URL `postgresql://YourUserName:YourPassword@localhost:5432/YourDatabaseName` should work.

## Database

You'll need a PostgreSQL database, with a single table named `settings`, with the following schema:

```
TABLE settings

user_id        CHAR(24) NOT NULL  PRIMARY KEY,
auth_token     UUID     NOT NULL,
device_id      UUID     NOT NULL,
timestamp_hash UUID     NOT NULL,
bot_id         CHAR(24) NOT NULL,
chat_id        CHAR(24) NOT NULL,
guild_id       BIGINT   NOT NULL,
name           VARCHAR(64),
avatar         TEXT,
prefix         SMALLINT DEFAULT 0
```
Contained in the `database/` directory there's a utility script for creating said table, on the URL set in `.env`. Beware this will delete the existing table!

## Running your bot
To run the bot, you need [NodeJS](https://nodejs.org/en/download/). 

First, navigate to your project's root directory. 

Then install the required packages:

```
npm install
```

Finally, run the application:

```
npm start
```

If you configured everything correctly, you should see:

```
Ready! Logged in as <your application name>, <your application ID>
```