# GCG Deck Builder

A deck-building tool for Genshin Impact's Genius Invokation TCG.

**Website:** https://genshincards.com

## Features

- Browse and search character and action cards.
- Build decks and import/export in-game deck codes.
- Share decks through generated URLs.
- Render visual decklists for sharing and tournament submissions.
- View detailed card information, high-resolution artwork, and related effects.

## About

Originally developed in November 2022, before the official release of Genius Invokation TCG, the website was created to help players explore cards, experiment with decks, and share decklists outside of the game.

Built with React and JavaScript and hosted on GitHub Pages.

## Technical Overview

- Client-side React application with shared deck state managed in a parent component.
- Deck construction with card quantity limits and deck validity checks.
- Custom deck serialization format using URL fragments, allowing users to share decks without a backend.
- Support for the official in-game deck code format, reverse-engineered in collaboration with community members using binary interleaving, byte offsets, and Base64 encoding.

## Community Adoption

The website was used for over a year by the competitive Genius Invokation TCG community for tournament deck submissions, decklist sharing, and broadcast graphics.

- Used in weekly community tournaments across North America, Europe, and Asia.
- Used by tournament organizers to collect and publish competitive decklists.
- Used by community content creators and streamers.

Examples of tournament usage:
- [GITCG Tournament Registration and Deck Submission Rules](https://www.reddit.com/r/GeniusInvokationTCG/comments/11l9iym/)
- [GITCG Weekly Tournament Results and Decklists](https://www.reddit.com/r/GeniusInvokationTCG/comments/109zxhw/)

## Press Coverage and Community References

- [PCGamesN — Genshin Impact TCG card catalogue and deck builder lets you get ahead](https://www.pcgamesn.com/genshin-impact/tcg-catalogue-deck-builder) (November 2022)
- [PCGamesN — Genshin Impact 3.3 maintenance times and Scaramouche details](https://www.pcgamesn.com/genshin-impact/3-3-maintenance-times-scaramouche-details)
- [TenTen — Rating EVERY Genshin TCG Card (23:46)](https://www.youtube.com/watch?v=jp4kFl81Ppw&t=1426s) (December 2022)
- [KeqingMains TCG Guides](https://cards.keqingmains.com/)

## AI Usage

In 2026, AI tools were used to assist with updating the card database, restoring image assets after an external hosting outage, cleaning up the existing codebase, and improving official deck code generation by incorporating a word filter. The vast majority of the original code and design was developed without AI assistance.
