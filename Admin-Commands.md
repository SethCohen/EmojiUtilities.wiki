Requires a role with `Administator` permissions.

- ### /config countmessages `flag: True|False`
    - Allows bot to count messages into server's db.
- ### /config countreacts `flag: True|False`
    - Allows bot to count reacts into server's db.
- ### /config countselfreacts `flag: True|False`
    - Allows bot to count self reacts (Where user reacted to their own message) into server's db.
- ### /config allownsfw `flag: True|False`
    - Allows for NSFW results with `/search` and `/random`
- ### /config togglecommand `command: <name>` `flag: True | False`
    - Disables/Enables a specified command completely, regardless of role or user perms.
- ### /resetdb
    - Resets all emoji records from a server's db. Doesn't reset a server's config settings though.