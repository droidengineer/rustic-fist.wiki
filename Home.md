# Welcome to the rustic-fist wiki!

This is a toy project and probably doesn't need these pages as help is available in the app, but a little more detail will be provided here.

## What is it?
`rustic-fist` is a command line application that provides an interface to query and manipulate data tables from the[FIST: Ultimate RPG](https://claymorerpgs.itch.io/) by [Claymore Roleplaying Games](http://claymorerpgs.com/), and uses FIST JSON Data](https://ululu.itch.io/fist-json-data) by [ululu](https://ululu.itch.io/) for the data backend.

## Why is it?
It's a toy project started when I wanted a way to query and randomly grab entries from the tables, or grab several and compile them into a view. It became the prototype for a later version, which is currently under active development.

## When is it?
As this code base serves as an ad-hoc separate repository for a prototype functioning and testing project, it is in constant flux. The end-point is a constantly moving target. While I try not to publish code that doesn't compile, the nature of its constant change introduces errors and though it compiles on my system(s), your mileage may vary. _Caveat Emptor_.

## How is it?
Rust and [JSON](https://crates.io/crates/serde_json). An [SQLite DB](https://crates.io/crates/rusqlite) can be created from the JSON files.

# Commands
> [!CAUTION]
> Not all commands are available at all times. Some commands do not display on the help menu. See the code for details.

> [!NOTE]
> The CLI (command line interface) takes your input, evaluates it to a valid command, and executes it against the data back-end. Output is formatted and displayed using a familiar filesystem kind of metaphor. 

## ls, dir
When you want to list the contents of a FIST: Ultimate Supply matrix.
`ls` without arguments dynamically gathers the size, tables, and entry data from the JSON data files and displays it in an "ls/dir" type format.

### roles
### traits
### matrix tables

## search
When you want to find a given entry from the tables.
### roles
### traits
### matrix


## random, rnd
### role
### trait
### npc
### enemy
### merc
### mission
### mission_prompt

### banner
### promo

## credits

## help



