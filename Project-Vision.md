# Project Vision

## The Problem

Warmane WotLK raids generate a lot of data — but that data dies in the chat window the moment the raid ends. Skada shows you the numbers while you're in combat, but there's no persistent record. Who was your top DPS on Sindragosa two weeks ago? How does your guild's Lich King progression compare to your first kill? Nobody knows.

## The Goal

Pizza Logs is a persistent, shareable record of every raid the guild has ever done.

- **Upload once** — any officer or raider can upload their combat log after the raid
- **See everything** — full DPS/HPS breakdowns per boss, per session, per player
- **Track progress** — compare this week's kill to last week's, see who's improving
- **Own your records** — milestones (#1 DPS on LK 25N, all-time best HPS on Valithria) tracked permanently

## Why Match Skada?

The parser is built to replicate [Skada-WoTLK](https://github.com/bkader/Skada-WoTLK) exactly — the same addon everyone uses in-game. If Pizza Logs shows a different number than your Skada, players won't trust it. If it shows the same number, they immediately do.

Every parsing decision (which events count as damage, how effective healing is calculated, what spells are excluded) is grounded directly in Skada's Lua source code.

## Who It's For

- **Raiders** who want to review their performance after a raid
- **Officers** who want to track progression and identify who's improving
- **Everyone** who wants to see their name on an all-time leaderboard
