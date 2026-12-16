# 15. Product Search

**Difficulty:** Intermediate  
**Estimated time:** 30–40 minutes

![assignment preview](./imgs/15-product-search.png)

## Goal

Build a searchable product list. Use the same component and props pattern you used for Student Cards.

## Starter data

Save these products in `data.js` and import them into `App`. Add matching images to your project's `public` folder.

```js
export const products = [
  { id: 1, title: "Desk Lamp", price: 25, description: "Adjustable reading light", image: "/lamp.jpg" },
  { id: 2, title: "Desk Mat", price: 12, description: "Non-slip writing surface", image: "/mat.jpg" },
  { id: 3, title: "Notebook", price: 5, description: "80 lined pages", image: "/notebook.jpg" }
];
```

## What to build

- Add a labelled search input and store the search text in state.
- Filter products by title as the user types. Ignore case and surrounding spaces.
- Pass the filtered array to `ProductList` as a prop. Use `.map()` with each product's ID as its key.
- Show each product's title, price, description and image with alt text.
- Display “No products found” for an empty result.

## Check your work

Searching for `DESK` should show two items. Searching for `phone` should show the empty message. Clearing the input should restore all three products.

## Optional challenge

Add a price sort that works alongside the search without modifying the original array.
