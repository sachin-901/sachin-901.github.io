# Homepage Portal (`sachin-901.github.io`)

A clean, searchable hub page listing your GitHub Pages websites with descriptions, tags, direct links, source-code links, light/dark mode, and a comparison table.

## Setup on GitHub Pages
1. Create a **public** repository named **`sachin-901.github.io`** (exact match to your username + `.github.io`).
2. Upload these files to the **root** of the repository:
   - `index.html`
   - `styles.css`
   - `README.md` (optional)
3. Go to **Settings → Pages → Build and deployment**, set **Deploy from a branch**, branch `main`, folder `/ (root)`, and click **Save**.
4. Your homepage will go live at **`https://sachin-901.github.io/`**.

## Important: check your 2 repo names
Open `index.html` and check the `TOOLS` list near the bottom (`repo: 'dvh-extractor'` and `repo: 'seq-boost-dvh'`). Replace them with the **exact** GitHub repository names you used for those two websites.

## How to add more websites later
Open `index.html` directly on GitHub (pencil icon) and add one new object to `const TOOLS = [...]`:

```js
{
  title: 'My New Tool',
  repo: 'my-new-tool-repo',
  category: 'Utility',
  icon: '⚡',
  accent: 'purple', // 'blue', 'teal', or 'purple'
  badge: 'Fast',
  description: 'One or two lines explaining what it does.',
  tags: ['Tag 1', 'Tag 2'],
},
```

Commit changes, wait ~1 minute, and your homepage updates automatically!
