# Description

ChestDrop plugin allows you to define regions do drop random loot chests.

# Installation

1. Download the plugin
1. Copy the jar file into the plugins folder
1. Restart the server 


# Download

Check [releases](https://github.com/SBPrime/ChestDrop/releases)

# Features:

* Custom messages
* Multiple regions for random drops
* Different items in each region
* NBT support
* Custom drop time and custom chest live

# Commands:

## **cdreload** - Reload the plugin config

**Usage:** /cdreload

**Permissions:** chestdrop.reload

## **cddump** - Dump item NBT

**Usage:** /cdump

**Permissions:** chestdrop.info

**Alias:** nbtdump, dumpnbt, nbt

## **cdrandom** - Gives a random item from kit.

**Usage:** /cdrandom <kit name>

**Permissions:** chestdrop.random

## **cddrop** - Start a chest drop.

**Usage:** /cddrop <kit name>

**Permissions:** chestdrop.drop

# The configuration file
All kits are stored in **kits.json** file. File structure:

    [
        {
            "name": "THE KIT NAME",
            "displayName": "THE KIT DISPLAY NAME",
            "world": "THE KIT REGION WORLD",
            "region": [MIN_X, MIN_Z, MAX_X, MAX_Z],
            
            
            
            
            
        },
        (...)
    ]

