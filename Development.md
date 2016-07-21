## Development dependencies

* postgres (`psql`, `createdb`, `dropdb`, etc)
  * `brew install postgres` or https://www.postgresql.org/download/
* ngrok
  * `brew install homebrew/binary/ngrok2` or https://ngrok.com/download
* Node 4.3.x or newer
  * `brew install node` or https://nodejs.org/

## Initial project setup

1. Install project dependencies
  * `npm install`
2. Create and populate your `.env` file
  * `npm run get-secrets`
    * You'll need to be connected to the [Bocoup VPN](https://github.com/bocoup/infrastructure/wiki/VPN-Access) or be in one of the Bocoup offices for this to work.
    * If you're not a Bocoup team member, see the [Manually creating a .env file](#manually-creating-a-env-file) instructions below.
3. Update the `.env` file, setting a custom database name, just for you
  * `DB_NAME=skillsbot-yourname`
4. Create your database
  * `npm run db:create`
5. Initialize the database
  * `npm run migrate:up`

### Manually creating a .env file

If you are not a Bocoup team member, you'll need to manually create a `.env` file in the project root that looks like this (referencing a PostgreSQL server and user you have administrative control of):

```
PGHOST=your_db_host
PGPORT=your_db_port
PGUSER=your_db_user
PGNAME=your_db_name
PGPASSWORD=your_db_password
SLACK_CLIENT_ID=
SLACK_CLIENT_SECRET=
```

### Querying the database

Assuming your `.env` file has the correct database credentials, any time you should be able to query the `slack_team` table (for example) with:

```bash
npm run db -- -c 'SELECT id, token, slack_id, is_active, created_at, updated_at FROM slack_team;'
```

## Ngrok setup

1. Run `ngrok http 8000` in a separate window. This process will need to stay running for a while.
1. Note the HTTPS url, it will look something like <https://e2d1dd50.ngrok.io>.

## Slack app setup

1. Create a new Slack app at <https://api.slack.com/apps/new>
  1. Enter an app name like "Skillsbot Yourname"
  1. Enter placeholder short and long descriptions like "lorem ipsum"
  1. Enter the HTTPS url from Ngrok step 3 in "Link to clear instructions"
  1. Click "Create app."
1. Click on "App Credentials" in the left nav.
  1. Update the `.env` file `SLACK_CLIENT_ID` and `SLACK_CLIENT_SECRET` with the Client ID and Client Secret from this page.
  1. Enter the HTTPS url with `/authorize` at the end into Redirect URI(s). It'll look something like <https://e2d1dd50.ngrok.io/authorize>
  1. Click "Save Changes."
1. Click on "Bot Users" in the left nav.
  1. Click the "Add a bot to this app" button.
  1. Change the name to something unique like `@skillsbot_yourname`.
  1. Click the "Add bot user" button.
1. Run the app server with `npm run start-dev`
1. Visit the HTTPS url in your browser.
1. Click the "Add to Slack" button.
1. Select your team.
1. Note the bot name and click the "Authorize" button.
  * You should see the node process create the bot.
  * You should be able to interact with the bot in DM, like `/dm @skillsbot_yourname help`.

## Importing Bocoup expertise data

1. Add the Bocoup db secrets to your `.env` file:
  * `ssh nest.bocoup.com cat /mnt/secrets/rds-bocoup-db/db/bocoup | sed 's/^PG/BOCOUP_DB_/' >> .env`
1. Tell the bot to migrate Bocoup expertise data to your database:
  * `/dm @ skillsbot_yourname bocoup-import`
1. Query the bot (eg. `me`, `find javascript`, etc) and verify that data imported correctly.

## Cleanup

1. Remove test database
   * `npm run db:drop`

## Notes

* You should be able to kill the node app and restart it, and the bot should restart automatically with the process.
* You should be able to find the bot in the list at <https://bocoup.slack.com/apps/manage> and click the "Remove App" button, which should cause the bot to log "account_inactive" error, which should result in the `slack_team` table in the database being updated, and the bot being stopped.
* You should be able to kill the node app and restart it, and only non-removed bots should restart automatically with the process.
* Multiple users should be able to authorize the same app (via the same HTTPS url) simultaneously, and it shouldn't start an additional bot. There should only ever be 1 bot, per app, per team.