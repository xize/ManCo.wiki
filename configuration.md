#how does it work?

to configure this plugin you need to know the permissions:

default users and admins should use this permission in order to use "/manco" as command:
- manco.command.manco

admins should use this permission to use the admin commands:

- manco.isadmin

after that admins can use the admin commands with "/manco help".

#how to create a crate?

when you type "/manco create <name>" a new inventory opens, when you added the items it automatic saves the crate after closing the inventory, you can edit the files either with "/manco edit <crate>" or inside the config.yml (less recommend).

you can remove the crate by using "/manco remove <name>".

#worldguard

when worldguard is enabled crates won't drop by default inside a region where the players build permission is set to false.
however for ops the issue is that they got build permissions everywhere.
for this we inject a new worldguard flag specially for ManCo :)

just add this flag within a worldguard region:
- "/region add flag <region> crate-flag deny" or "/region add flag <region> crate-flag allow"

in this case you can also just allow crate drops for all players in a certain region.