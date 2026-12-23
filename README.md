# Bianca's Very Normal Place

> Bianca is currently unavailable, so you may control her temporarily.
> Please return her before midnight.
> The cat has been informed. He did not care.

![Bianca walking across a purple checkered floor with her cat, surrounded by a witch, a robot, a skeleton, Death and other residents](docs/images/walk.webp)

This is meant to become my portfolio, in the shape of a small RPG village: you wander around and find out about me from the things that live there. That is the plan. Today it is a checkered floor, me, the cat and eleven residents who stand very still.

You can walk, or run, in eight directions. The cat moves on the same keys and refuses to run. Nobody talks yet, and nobody is in the way, because there is no collision.

| Key | What it does |
| --- | --- |
| W A S D or arrows | walk (both of you) |
| Shift | run (just her) |

## Running it

```sh
npm install
npm run dev
```

Then open http://localhost:3000. The residents have fixed positions, so you need a wide window (around 1650 px) to meet all of them.

It is Next.js 16, React 19 and plain sprite sheets moved around with `requestAnimationFrame`. No game engine.

## The rest of the village

![Five pixel art buildings: a coffee shop inside a mug, an observatory, a lab full of tanks, a tall library house and a potion shop](docs/images/buildings.webp)

The buildings are already drawn and sit in `public/houses/`, waiting for someone to put them on the map.

What should happen inside them is written down in [the design document](documents/idee_scritte_bene.md). The looser notes are in [documents/idee.md](documents/idee.md), in Italian.

There is also [very-normal-place](https://github.com/BIA3IA/very-normal-place), the same village started in Godot, where the clock tower and the fountain are already standing.
