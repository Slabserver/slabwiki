---
title: Lobby
icon: compass
weight: 1
description: 'The floating island lobby for the Nexus, built by maketues.'
infobox:
  image: '/images/articles/nexus-lobby.jpg'
  Type: 'hub'
  Server: 'Nexus'
  Designers: 'maketues'
  Status: 'Live'
  Navigator: '/navigator'
---
The **Lobby** is the first thing you see when you join `nexus.slabserver.org`: a
beautiful build built by [maketues](https://www.youtube.com/@maketues4195), with an island for each server.
From here you can walk, glide or warp to everything else on the Nexus.

## Getting around

- **Navigator.** The compass in your hotbar (or `/navigator`) opens a
  menu of every server. Click one to go there. The boat takes you back to
  the boat you started on.
- **NPCs.** Each server has a player NPC standing on its island. Click it to
  warp.
- **Elytra.** There's one in your inventory. Put it on for gliding and a big
  jump boost, so you can hop between islands.
- **Don't fall.**

Servers start on demand, so the first person to join one waits around 30
seconds while it boots.

## Where to go

| Destination | What it is |
|---|---|
| [Decked Out](/nexus/decked-out/) | Your own dungeon run, with two versions of the map. |
| [Hurtin' Slabbers](/nexus/hurtin-slabbers/) | maketues' parkour platformer. |
| [Spectator Servers](/nexus/spectator-servers/) | Seasons 1, [2](/survival/season-2/) and [3](/survival/season-3/), plus the [April Fools 2026](/survival/season-4/april-fools-2026/) world, frozen as they were left. |
| [Etho LP World](/nexus/etho-lp-world/) | Etho's Let's Play world at any episode. |
| [Season 4](/survival/season-4/) | Back to the current survival season. |

## Things to find

- **Leaderboards** for the most compasses delivered in Decked Out and the best
  Hurtin' Slabbers times.
- **The wrench.** Right-click another player

## Under the hood

The old lobby was a Paper server with plugins. This one is written from scratch
on [Minestom](https://minestom.net), a Minecraft server library with no world
simulation it doesn't need, so it is light to run even with a lot of players online.
When nobody is online it drops from 20 ticks a second to 1. This server brought the footprint from 2.5gb to just 0.3gb of memory.