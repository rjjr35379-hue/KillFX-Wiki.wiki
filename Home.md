# KillFX Wiki

> **KillFX** is a client-side Fabric mod that plays 3D ".bbmodel" animations at the location of every player death.

---

## Table of Contents
1. [Getting Started](./01-getting-started.md)
2. [Configuration](./02-configuration.md)
3. [Creating Effects](./03-creating-effects.md)
4. [Animation Reference](./04-animation-reference.md)
5. [Model Capabilities and Limits](./05-capabilities.md)
6. [Troubleshooting](./06-troubleshooting.md)

---

## rules to follow when making a player
You would drop custom effects in .minecraft/config/killfx/effects/*.bbmodel
Skin Texture of the player has to be renamed to player if you want the victim's skin be mapped onto the model(case sensetive)
only 1 animation support for now
client side only no external mods for the server needed

---

## How It Works
when the player dies the manager detects deathtime then spawns the active kill effect at the death pos hides the player vanilla entity via mixin then it renders the bbmodel it applies bone hierarchy transforms and For faces on texture slot named "player" swaps it into the victims skin then when you respawn you reappear again

# 1 — Getting Started


