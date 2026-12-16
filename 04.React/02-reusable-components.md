# 02. Reusable Components

**Difficulty:** Very easy  
**Estimated time:** 15–20 minutes

![assignment preview](./imgs/02-reusable-components.png)

## Goal

Build a reusable card and change its content by passing props.

## What to build

- Create a `MediaCard` component that accepts `title`, `body` and `imageUrl`.
- Return an article with a heading, paragraph and image. Use the title as the image's alt text when it describes the photo.
- Render two cards in `App` with different destinations and photos.
- Pass JSX as one card's body to make a phrase bold without editing `MediaCard`.

## Optional challenge

Create a `Gate` component that accepts an `isOpen` boolean. Render it twice with `isOpen={true}` and `isOpen={false}`. Check that the labels read “Open” and “Closed”.
