---
title: Echohawk now watches message edits | v0.3.0
date: 2026-12-22T01:22:00+01:00
summary: In v0.3.0, an edited message replaces its old version in Echohawk's cache, so only what's actually in the chat counts toward spam detection.
project: echohawk
image: null
draft: false
updated: ''
---

Echohawk compares each new message against a user's recent messages and steps in when they repeat themselves too often. Up to v0.2.x, it only looked at messages when they were _sent_ and ignored edits entirely, because there was no need until now. However, I had the idea of adding it for a bit and someone requested this feature - so I added it.

To add edit support, we first had to decide what happens to the old version when a message is edited.

## Option 1: Keep the old version

Echohawk could store both the old and new text and compare future messages against both. That would catch more, but it would also count text that's no longer in the chat. Someone who edited a spammy message into something harmless would still be matched against what they took back.

It would also mean editing a message 2 times very similarly, could maybe falsely trigger similarity checks against the same message.

## Option 2: Replace it

The edited text replaces the old one in the cache, so only what's currently visible counts. This is what Echohawk does now.

## An example

A user posts two harmless messages:

> hey, anyone around?

> just finished the new update, looks great

Then they edit both into:

> FREE NITRO at sketchy-link.example

Before v0.3.0, nothing happened. Both messages had already been checked when they were sent, and the cache still held the harmless versions.

Now, editing the second message updates its cached entry and compares it against the user's other messages. The first message already says the same thing, so this counts as a match. The next copy pushes the counter further.

It works the other way too. If they edit the spam back into something harmless, the spam text leaves the cache and won't match anything later.

## Two small rules that came with it

- A message only counts once. Otherwise, someone could edit the same message back and forth and push the counter up each time. A small set in Valkey remembers which messages have already counted.
- Edits that don't change the text are skipped. Discord also sends an "edit" when a link preview loads, and that shouldn't be treated as a new version. Dumb, but we have to live with it...

## What's not covered

- Edits to messages that have already left the cache (too old, or pushed out by newer ones) are ignored.
- Deleted messages stay in the cache until they expire, because Discord's delete event doesn't say who wrote the message and I like this design more.
However, this could cause a false positive result. If someone accidentally sends a message to the wrong channel, deletes it, and then sends it to the correct channel twice, it could trigger the bot.

This release also upgrades disgo to v0.21.0. Discord now finally gives us the whole message object in a message update event, saving me a headache with caching.
