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

## Create database:
1. [Install](https://dev.mysql.com/downloads/installer/) MySql
2. [Create a New User](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql) with ALL PRIVILEGES.
3. Create database
    * `mysql -u [username] -p`
    * `CREATE DATABASE MultiOff;`
    * `USE MultiOff;`
    * Use [multioff.sql](https://github.com/Kuellar/multi-off/blob/master/docs/multioff.sql) commands


