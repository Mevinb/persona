# Local runtime data

Conversation history, stored facts, preferences, feedback, SQLite databases,
logs, generated run results, and learned models belong to the local user.
These files are ignored by Git and must not be committed or uploaded.

The memory classes create fresh database directories and schemas when storage
does not exist. Rebuild generated training models locally when needed. A new
checkout should start without another user's conversations or learned memory.

The tracked configuration and curated training datasets are source material.
Keep personal runtime exports and any datasets derived from private
conversations out of those tracked files.
