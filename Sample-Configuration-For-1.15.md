This section contains sample configuration, modified from the default, to show how it should be set up without relying on placeholders.

For more details on what each of the configuration does, check https://github.com/iCaitlyn/MoreFish/wiki/Configuration

## config.yml

```YAML
#
# MoreFish Configuration by elsiff
#
# Wiki: https://github.com/elsiff/MoreFish/wiki
#
# Warning: DO NOT edit rewards.yml with your file editor, instead use in-game command '/mf rewards'.
#

version: 300

general:
  locale: 'en'
  check-update: true
  auto-start: false
  use-boss-bar: true
  only-for-contest: false
  no-fishing-unless-contest: false
  contest-disabled-worlds: []
  replace-only-fish: false
  save-records: false
contest-prizes:
  1:
    commands:
      - "eco give @p 100"
      - "minecraft:tell @p You have won $100 for getting 1st in the fishing competition!"
  2:
    commands:
      - "eco give @p 50"
      - "minecraft:tell @p You have won $50 for getting 2nd in the fishing competition!"
  3:
    commands:
      - "eco give @p 30"
      - "minecraft:tell @p You have won $30 for getting 3rd in the fishing competition!"
  4~:
    commands:
      - "eco give @p 10"
      - "minecraft:tell @p You have won $10 for getting 4th~ in the fishing competition!"

auto-running:
  enable: false
  required-players: 5
  timer: 300
  # HH:mm (H: 0-23, m: 0-59)
  start-time:
  - "09:00"
  - "11:30"
  - "14:00"
  - "18:00"
  - "21:00"

fish-shop:
  enable: false
  multiplier: 0.1
  round-decimal-points: true
  sign:
    title: "&b&l[FishShop]"
    creation: "[FishShop]"

# -- Announcement Value --
# '-1' means server broadcast
# '0' is only for the catcher
# Positive number means the block radius of announcing messages
messages:
  announce-catch: -1
  announce-new-1st: -1
  only-announce-fishing-rod: false
  broadcast-start: true
  broadcast-stop: true
  show-top-on-ending: true
  contest-bar-color: 'blue'
  top-number: 3
```

## locale/fish_en.yml

```YAML
#
# fish_en.yml for MoreFish
# by elsiff
#
# Wiki:
# - https://github.com/elsiff/MoreFish/wiki/Custom-Fish-Tutorial
# - https://github.com/elsiff/MoreFish/wiki/Custom-Rarity-Tutorial
#

version: 300

# %player% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
# %rarity% - The rarity of fish (upper case)
# %rarity_color% - The color of rarity
# %length% - The length of fish
# %fish% - The name of fish
item-format:
  display-name: "%rarity_color%%fish%"
  lore:
    - "&7%length%cm"
    - "&7Caught by %player%"

rarity-list:
  common:
    display-name: "COMMON"
    default: true
    color: "reset"
    additional-price: 0.0
    announcement: 0
    no-display: true
  junk:
    display-name: "JUNK"
    chance: 1
    color: "gray"
    additional-price: -999999
    no-display: true
  rare:
    display-name: "RARE"
    chance: 22
    color: "aqua"
    additional-price: 3.0
  epic:
    display-name: "EPIC"
    chance: 6.5
    color: "light_purple"
    additional-price: 4.0
  legendary:
    display-name: "LEGENDARY"
    chance: 0.5
    color: "green"
    additional-price: 5.0
    firework: true

fish-list:
  common:
    Shrimp:
      display-name: "Shrimp"
      length-min: 3
      length-max: 8
      icon:
        id: "minecraft:cod"
    Anchovy:
      display-name: "Anchovy"
      length-min: 7
      length-max: 13
      icon:
        id: "minecraft:cod"
    Croaker:
      display-name: "Croaker"
      length-min: 12
      length-max: 15
      icon:
        id: "minecraft:cod"
    Crab:
      display-name: "Crab"
      length-min: 10
      length-max: 15
      icon:
        id: "minecraft:cod"
    Mackerel:
      display-name: "Mackerel"
      length-min: 15
      length-max: 30
      icon:
        id: "minecraft:cod"
    Herring:
      display-name: "Herring"
      length-min: 20
      length-max: 30
      icon:
        id: "minecraft:cod"
  junk:
    Pie:
      display-name: "Pie"
      length-min: 3.14
      length-max: 3.14
      icon:
        id: "minecraft:pumpkin_pie"
      skip-item-format: true
    Magikarp:
      display-name: "Magikarp"
      length-min: 25
      length-max: 35
      icon:
        id: "minecraft:cod"
        lore:
          - "&7Magikarp used Splash!"
      skip-item-format: false
    Breadfish:
      display-name: "Breadfish"
      length-min: 10
      length-max: 30
      icon:
        id: "minecraft:bread"
        lore:
          - "&7Tell me have you seen"
          - "&7the marvellous breadfish"
      skip-item-format: false
    WoodenAxe:
      display-name: "Admin's Wooden Axe"
      length-min: 16
      length-max: 16
      icon:
        id: "minecraft:wooden_axe"
        lore:
          - "&7//cut"
      skip-item-format: false
    FishingRod:
      display-name: "Fishing Rod That Someone Dropped Hitting 'Q' By Mistake"
      length-min: 16
      length-max: 16
      icon:
        id: "minecraft:fishing_rod"
        durability: 30
      skip-item-format: true
    SpongeBob:
      display-name: "Nice Cook Of The Krusty Krab"
      length-min: 16
      length-max: 16
      icon:
        id: "minecraft:sponge"
      skip-item-format: true
  rare:
    Jellyfish:
      display-name: "Jellyfish"
      length-min: 20
      length-max: 40
      icon:
        id: "minecraft:cod"
      commands:
        - "minecraft:effect give @p minecraft:poison 3 1"
        - "tellraw @p [\"\",{\"text\":\"[Fishing]\",\"color\":\"aqua\"},{\"text\":\" The jellyfish made you feel very bad!\",\"color\":\"none\"}]"
    Squid:
      display-name: "Squid"
      length-min: 30
      length-max: 50
      icon:
        id: "minecraft:ink_sac"
      commands:
        - "minecraft:effect give @p minecraft:blindness 5 1"
        - "tellraw @p [\"\",{\"text\":\"[Fishing]\",\"color\":\"aqua\"},{\"text\":\" The squid gifted you some darkness!\",\"color\":\"none\"}]"
    Flatfish:
      display-name: "Flatfish"
      length-min: 40
      length-max: 75
      icon:
        id: "minecraft:cod"
    SeaBream:
      display-name: "Sea Bream"
      length-min: 50
      length-max: 70
      icon:
        id: "minecraft:cod"
    SeaBass:
      display-name: "Sea Bass"
      length-min: 60
      length-max: 100
      icon:
        id: "minecraft:cod"
  epic:
    Clownfish:
      display-name: "Clownfish"
      length-min: 10
      length-max: 18
      icon:
        id: "minecraft:tropical_fish"
        durability: 2
    Pufferfish:
      display-name: "Pufferfish"
      length-min: 20
      length-max: 30
      icon:
        id: "minecraft:pufferfish"
        durability: 3
    SeaTurtle:
      display-name: "Sea Turtle"
      length-min: 90
      length-max: 130
      icon:
        id: "minecraft:cod"
    Salmon:
      display-name: "Salmon"
      length-min: 100
      length-max: 130
      icon:
        id: "minecraft:salmon"
        durability: 1
    BlackDrum:
      display-name: "Black Drum"
      length-min: 100
      length-max: 180
      icon:
        id: "minecraft:cod"
    Tuna:
      display-name: "Tuna"
      length-min: 130
      length-max: 180
      icon:
        id: "minecraft:cod"
  legendary:
    BlueShark:
      display-name: "Blue Shark"
      length-min: 160
      length-max: 240
      icon:
        id: "minecraft:cod"
        lore:
          - "&7&oThe Toughest Fish"
          - "&7Get &9Strength I (2:00)&7 when you eat it."
      food-effects:
        commands:
          - "minecraft:effect give @p minecraft:strength 120 1"
    PygmyWhale:
      display-name: "Pygmy Whale"
      length-min: 600
      length-max: 650
      icon:
        id: "minecraft:cod"
        lore:
          - "&7&oThe Biggest Fish"
          - "&7Get &9full health and hunger&7"
          - "when you eat it."
      food-effects:
        points: 20
        saturation: 14.4
        commands:
          - "minecraft:effect give @p minecraft:regeneration 2 127"
```

## locale/lang_en.yml

```YAML
#
# lang_en.yml for MoreFish
# by elsiff
#

version: 211

# %player% - The name of fisher
# %length% - The length of fish
# %rarity% - The rarity of fish (upper case)
# %rarity_color% - The color of rarity
# %fish% - The name of fish
# %fish_with_rarity% - The text whose format is "[Rarity] [Fish Name]" (with color)
catch-fish: "&b[MoreFish]&r &e%player%&r caught %rarity_color%%length%cm &l%fish_with_rarity%"
get-1st: "&b[MoreFish]&r &e%player%&r is now the new 1st!"
no-fishing-allowed: "&b[MoreFish]&r You can't fish unless the contest is ongoing."

# %time% - The left time of contest (e.g. 1m 23s)
contest-start: "&b[MoreFish]&r The fishing contest has started!"
contest-start-timer: "&b[MoreFish]&r This contest will end in %time%."
contest-stop: "&b[MoreFish]&r The fishing contest has ended!"
timer-boss-bar: "&b&lFishing Contest &r[%time% left]"
time-format-minutes: "m"
time-format-seconds: "s"

# %ordinal% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
# %number% - The numeric rank of player
# %player% - The name of fisher
# %length% - The length of fish
# %fish% - The name of fish
top-list: "&b[MoreFish]&r &e%ordinal%. &7: %player%, %length%cm %fish%"
top-no-record: "&b[MoreFish]&r Nobody made any record yet."
top-mine: "&b[MoreFish]&r You're %ordinal%: %length%cm %fish%"
top-mine-no-record: "&b[MoreFish]&r You didn't get any record."

# %amount% - The amount of given money
# %ordinal% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
# %number% - The numeric rank of player
# %player% - The name of fisher
reward: "&b[MoreFish]&r You've got &e%item%&r as the %ordinal% reward of contest!"
reward-cash-prize: "&b[MoreFish]&r You've got &e%amount%&r as the %ordinal% reward of contest!"

no-permission: "&b[MoreFish]&r You don't have the permission."
already-ongoing: "&b[MoreFish]&r The contest is already ongoing."
already-stopped: "&b[MoreFish]&r The contest is already stopped."
not-number: "&b[MoreFish]&r '%s' is invalid number."
not-positive: "&b[MoreFish]&r Only positive number is available."
not-ongoing: "&b[MoreFish]&r The contest isn't ongoing now."
clear-records: "&b[MoreFish]&r The records has been cleared successfully."
reload-config: "&b[MoreFish]&r Reloaded the config successfully."
failed-to-reload: "&b[MoreFish]&r Failed to reload: Please check your console."
in-game-command: "&b[MoreFish]&r This is an in-game command."
shop-disabled: "&b[MoreFish]&r Fish Shop is disabled now."
player-not-found: "&b[MoreFish]&r There's no player named '%s'."
forced-player-to-shop: "&b[MoreFish]&r Forced %s to open Shop GUI."
invalid-command: "&b[MoreFish]&r That's an invalid command."

rewards-gui-title: "Set the rewards of contest"
rewards-guide-icon-name: "&bPut your items to the slots!"
rewards-guide-icon-lore:
  - "&7The first slot means"
  - "&7the reward of 1st,"
  - "&7and the second one means"
  - "&7the reward of 2nd."
  - "&78th slot is for consolation."
  - "&7Empty slots mean no reward."
rewards-sign-icon-name: "&bCash Prizes"
rewards-sign-icon-lore:
  - "&7The second row is for"
  - "&7cash prizes."
  - "&7Click the emeralds"
  - "&7to edit the values."
rewards-consolation: "consolation"
rewards-emerald-icon-name: "&aPrize for %ordinal%: $&2%amount%"
rewards-emerald-icon-lore:
  - "&7Click to edit it"
enter-cash-prize:
  - "&b[MoreFish]&r Enter the value with your chat."
  - "&b[MoreFish]&r Or type 'cancel' to stop editing."
entered-cancel: "&b[MoreFish]&r Stopped editing mode."
entered-not-number: "&b[MoreFish]&r '%s' is not valid number. Please enter number again."
entered-not-positive: "&b[MoreFish]&r The number can't be negative. Please enter correct number."
entered-successfully: "&b[MoreFish]&r The value have been entered."
saved-changes: "&b[MoreFish]&r The changes have been saved."

# %price% - The price of fish
shop-gui-title: "Put your fish to sell"
shop-emerald-icon-name: "&aSell for $%price%"
shop-sold: "&b[MoreFish]&r You sold fish for &a$%price%&r."
shop-no-fish: "&b[MoreFish]&r There's no fish to sell. Please put them on the slots."
created-sign-shop: "&b[MoreFish]&r You've created the Fish Shop!"

old-file: "&c[MoreFish] Your %s is too old! Please make it up-to-date."
new-version:
  - "&b[MoreFish]&r New version found: %s"
  - "&b[MoreFish]&r https://www.spigotmc.org/resources/morefish.22926/"
```