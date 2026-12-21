<!-- Author: Neil Mitchell | Creator: Neil Mitchell | Last Modified By: Neil Mitchell -->
# Project Vision

## The Problem

Warmane WotLK raids generate useful data, but an in-game meter does not provide a lasting, shareable history of boss attempts and player progress.

## The Goal

Pizza Logs keeps a persistent record for the PizzaWarriors community and the raid groups represented in uploaded logs.

- Upload a combat log after the raid.
- Review damage, healing, absorbs, boss attempts and player details.
- Compare recorded raids and find earlier results.
- Keep leaderboard records and milestones available after the raid night.

## Why Match Skada?

Skada-WoTLK provides the authority for supported damage events and effective-healing primitives. Pizza Logs keeps those definitions explicit so players can understand comparisons with their in-game meter.

Named analytical views can combine stored metrics. The combined healing view includes effective healing and attributed absorbs. It does not redefine effective healing itself.

Parser decisions should follow source behavior, supported Warmane evidence and the [parser contract](https://github.com/CRSD-Lau/Pizza-Logs/blob/main/docs/parser-contract.md). Complete equivalence with another reporting service is not assumed. Missing evidence should remain visible as unknown or unattributed.

## Who It Is For

- Raiders reviewing their recorded performance.
- Officers examining progression and roster context.
- Guild members looking for historical reports and records.

The product centers on post-raid uploads. It does not promise live during-raid tracking or automatic correction of historical reports.
