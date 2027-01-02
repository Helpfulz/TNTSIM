# TNTSIM

Test Minecraft TNT payloads in your browser: nukes, stab shots, rings and swing. Snap blocks together on the left, press **Start test**, and watch the TNT fly and break blocks in 3D on the right.

It is one file, `index.html`. You can also download it and open it without internet.

## Test it in the real game

**Save for Litematica** saves your payload as a `.litematic` file for Minecraft Java 26.3: a small machine of command blocks with a button. Paste it on the ground in a creative world and press the button. The payload lands 20 blocks to the east.

## What it copies from Minecraft Java 26.3

- How TNT moves, falls and bumps into blocks
- How blasts push other TNT
- How blasts break blocks, with real blast resistance for 28 kinds of blocks
- TNT blocks lighting each other
- Slime, honey, cobweb and soul sand
- Tick priority: when waits end in the same tick, the lowest priority number (-3 to 3) goes first, then the one that started first

The engine is written from scratch. It was checked against the real game, tick by tick.

## What it does not do

- Falling sand and gravel
- Flowing water
- Redstone blocks. You pick the priority on a **Wait** block yourself, like -1 for a repeater that turns on

---

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft. The block textures belong to Mojang.
