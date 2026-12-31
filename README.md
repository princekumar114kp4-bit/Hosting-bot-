# Hosting-bot-

## v25: group log

- Events are posted as a premium card to the log group (default `@U_BOTS_Chats`).
- Set the `LOG_GROUP` environment variable to change the group (a @username or a numeric chat id). An empty value turns the log off.
- The bot must be a member of the group, as an admin, so it can post.
- Logged: new users (first time they get in), file uploads and GitHub deploys, bot start and stop from the panel, bans, and security incidents.
- Only names, ids, file names and sizes are logged. Message text, file contents and secrets are never logged.
