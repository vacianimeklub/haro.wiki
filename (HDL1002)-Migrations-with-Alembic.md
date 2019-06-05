- Draft started: 2019-06-05
- Status: active

## Decision and reasoning

Haro will use Alembic for managing migrations. The database schema and all changes to it should be described via Alembic migrations from now on.

### Reasoning

Alembic is considered as a standard tool for migrations on SQLAlchemy (it's written by the same person who started SQLAlchemy). It also looks fairly often used in the Flask world. The most important feature what I would look for in any similar tool is to be able to generate migrations automatically. This and the mentality which emphasizes that the generated migrations might not be perfect and encourages the developers to manually finetune them are the main reasons why I like this tool. Also, it's capable of producing the SQL statements which should be run, which can be useful if I don't want to / can't run Alembic straightly on the production database for some reason.

## Implementation notes

Alembic was added to the project in https://github.com/vacianimeklub/haro/pull/2 to make the migration required for the voting feature possible.