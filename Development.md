# Requeriments

* [Python](https://www.python.org/): To run the project.
* [Mysql](https://www.mysql.com/): To store persistent data.

# File composition

### Main files
* [bot.py](https://github.com/Kuellar/multi-off/blob/master/bot.py): Core and Discord commands.
* [model.py](https://github.com/Kuellar/multi-off/blob/master/model.py): Mysql model by SQLAlchemy.
* [osu.py](https://github.com/Kuellar/multi-off/blob/master/osu.py): Osu api communication.
* [utils.py](https://github.com/Kuellar/multi-off/blob/master/utils.py): Utils methods for everything.
* [.env](https://github.com/Kuellar/multi-off/blob/master/.env.example): Environment variables.
### Not that important
* [requirements.txt](https://github.com/Kuellar/multi-off/blob/master/docs/requirements.txt): For python fast start.
* [multioff.sql](https://github.com/Kuellar/multi-off/blob/master/docs/multioff.sql): Create mysql tables and relations.
* [database_diagram.JPG](https://github.com/Kuellar/multi-off/blob/master/docs/database_diagram.JPG): Just a diagram of the above.

# Setup

## Setup database:
1. [Install](https://dev.mysql.com/downloads/installer/) MySql
2. [Create a New User](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql) with ALL PRIVILEGES.
3. Create database
    * `mysql -u [username] -p`
    * `CREATE DATABASE MultiOff;`
    * `USE MultiOff;`
    * Use [multioff.sql](https://github.com/Kuellar/multi-off/blob/master/docs/multioff.sql) commands

## Setup Discord bot:
1. [Creating a Bot Account](https://discordpy.readthedocs.io/en/stable/discord.html#creating-a-bot-account)
2. Copy your TOKEN for `.env`
3. [Inviting Your Bot](https://discordpy.readthedocs.io/en/stable/discord.html#inviting-your-bot) with `Administrator` permission.

## Setup OSU permissions:
1. Register an OAuth application on your [account settings page](https://osu.ppy.sh/home/account/edit#new-oauth-application).
2. Copy your ID client and SECRET for `.env`

## Setup Environment Variables (.env):
1.- Create a [`.env`](https://github.com/Kuellar/multi-off/blob/master/docs/.env.example) file at Root Directory
```
DISCORD_TOKEN=...
db_host=localhost
db_user=...
db_password=...
db_database=multioff
osu_id=...
osu_secret=...
DEBUG=True
delta_time=-3
```
##
Done :)