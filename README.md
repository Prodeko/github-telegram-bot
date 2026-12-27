# Github-Telegram-bot :satellite::hammer:

Simple Github webhook and Telegram bot that sends a summary of commit messages whenever changes are pushed to Github.

Built in rust - not that it matters, except when replacing a JVM bot that eats 500 megabytes of RAM when idle -, wrapped in a docker container, runs in an Azure app service and simply throws a message at the Telegram API whenever something is pushed. No additional features whatsoever.

Simple but useful. Configured for Prodeko as an organization webhook. Has been keeping people up-to-date on what is happening for many years.

