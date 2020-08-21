Every command should start with "/morefish", "/mf", or "/fish".
## Help

Display help for the plugin.

**Usage:** help

**Example:** /morefish help
## Begin

Begin the fishing contest.

**Required permission:**

* morefish.admin

**Usage:** begin (runningTime)

* runningTime - The running time of the contest. Its unit is seconds.

**Example:**

* /morefish start
* /morefish begin 300 - Hold the fishing contest for 5 minutes.

## Suspend

Suspend the fishing contest. Prizing and announcing ranking would be skipped.

**Required permission:**

* morefish.admin

**Usage:** suspend

**Example:** /morefish suspend
## End

End the fishing contest. Give prizes and announce ranking to players.

**Required permission:**

* morefish.admin

**Usage:** end

**Example:** /morefish end
## Clear

Clear the ranking of the contest.

**Required permission:**

* morefish.admin

**Usage:** clear

**Example:** /morefish clear
## Reload

Reload the configuration files. Some features may require the server reboot.

**Required permission:**

* morefish.admin

**Usage:** reload

**Example:** /morefish reload
## Top

Display the records of the fishing contest.

**Required permission:**

* morefish.top

**Usage:** top

**Example:**

* /morefish top
* /morefish ranking

## Shop

Open the fish shop. If the variable 'player' is specified, display the shop to that player (requires 'morefish.admin' permission).

**Usage:** shop [player]

**Example:**

* /fish shop
* /morefish shop Notch

## Rewards

This command has been removed on 3.0.0 release. Edit config.yml instead.