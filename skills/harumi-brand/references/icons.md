# Harumi icons

Version 1.4.1, updated 2026-12-29.

An icon helps people find an action or read a status. The word beside it says what it means. Harumi uses the free Iconsax set in one style, Linear.

## Decide if you need one

| Material | Icons |
| --- | --- |
| Screens, web pages and prototypes | On buttons and links, next to a status, on an empty screen. |
| Presentations and documents | Only to mark a status, in a table or in a list where every line is a status, such as “Order 1184 delivered.” Leave them out of covers, titles, bullets, cards and charts. |
| Email and messages | None. No emoji in their place. |

If the page reads just as well without the icon, leave it out. When someone asks for icons to brighten a page, offer a table or a chart that carries information, or the Picture and headline layout on a slide. Add icons only where they mark a status. Say why in your reply. If they still want them, use one icon per item, from the lists below and beside its words.

- **Keep the word.** Only search, close and the arrows can stand alone. Give those a label that screen readers can read aloud.
- **Give each icon one meaning.** When a truck stands for a delivery, use it for deliveries everywhere in the product.
- **Leave stories to the prints.** An icon points to something. For a cover or an opening page, choose an illustration.

## Choose by meaning

Look here first and keep these meanings. The name in the table is the name in the code.

**Planning**

| Name | Use it for |
| --- | --- |
| `calendar` | A date or the week’s plan |
| `calendar-tick` | A date the team confirmed |
| `clock` | The time a job starts |
| `timer` | How long a job takes |
| `task-square` | Orders to plan or review |
| `routing` | The route an order takes |
| `hierarchy` | Steps that depend on each other |
| `status-up` | A result that improved |

**Production**

| Name | Use it for |
| --- | --- |
| `cpu-setting` | A machine or its settings |
| `layer` | Coils or sheets in stock |
| `ruler` | Width, thickness or length |
| `setting-4` | Rules a planner can adjust |
| `activity` | How a line is running |
| `danger` | Something needs attention |
| `box` | A finished order |
| `swap-horizontal-01` | Two jobs that change places |

**Delivery**

| Name | Use it for |
| --- | --- |
| `truck` | A delivery |
| `truck-fast` | A delivery on its way |
| `truck-time` | A delivery that is waiting |
| `truck-tick` | A delivery that arrived |
| `box-tick` | An order checked and packed |
| `location` | A plant or a customer’s site |
| `map` | Where plants and customers are |
| `people` | The crew or a team |

**Actions**

| Name | Use it for |
| --- | --- |
| `search` | Find an order |
| `filter` | Show fewer results |
| `add-circle` | Add an order or a rule |
| `edit-2` | Change a value |
| `copy` | Copy to the clipboard |
| `import-arrow-01` | Download a file |
| `export-arrow-01` | Upload or share a file |
| `refresh-circle` | Update the data |

These can stand alone, with a label for screen readers:

| Name | Use it to |
| --- | --- |
| `search` | Search |
| `close-circle` | Close a panel or clear a field |
| `arrow-right-01` | Open a page or go to the next one |
| `arrow-left-01` | Go back |
| `arrow-down-02` | Open a list |

If none fits, choose another free Linear icon and name it under Assumed in the review note. The names are at https://app.iconsax.io/ and in `node_modules/iconsax/dist/manifest.json`, once the package is installed. Do not mix in another style or another set, and do not draw one yourself.

## Set the size and color

| Size | Use it for | Example of a pair |
| --- | --- | --- |
| 16 px | Captions and tables | Graphite on White |
| 20 px | Buttons and links | Ivory on Evergreen |
| 24 px | Status and alerts | Evergreen on Dew |
| 32 px | Empty screens | Sky on Marine |

- Scale the whole icon, line included. The line is 1.5 px on a 24 px icon.
- Give the icon the color of the text beside it, from an approved pair. A status never depends on color alone.
- The pairs in the table are examples. An empty screen does not need a colored panel.
- Leave about half the width of the icon between it and the word, and center both on the same line. On slides and printed pages, ignore the sizes in pixels and make the icon about as tall as that line of text.
- In a table, start the icon at the left edge of the column heading. Beside 16 px text a status icon is 20 or 24 px. Keep 16 px for captions.
- The truck icons differ only in a small mark, so the word has to tell them apart.

## Get the drawing

- In code, run `npm install iconsax`, import `"iconsax"` once and write `<iconsax-icon name="truck" type="linear" size="24"></iconsax-icon>`. It takes the color of the text. If the project already has its own icon component, use that. In a single HTML file, place the drawing as inline SVG with `currentColor`.
- For a slide, a document or a single HTML file, install the same package and read the drawing from `node_modules/iconsax/dist/data`. Each JSON file there holds one category, as `{ name: { linear: svg } }`. Some names repeat with another drawing, so take the category from `manifest.json`. The drawings come in white or black, so set every stroke and fill that has a color to the color of the text. On a slide or a page, place it as an SVG with a PNG fallback, or as a PNG at least 384 px wide.
- A PowerPoint table cell cannot hold a picture. Put the icon over the table and make room for it with a paragraph indent, because some apps ignore the cell margin. Keep the row tall enough for its text to wrap once. In Word, place the icon in line with the text inside the cell.
- In Figma, use the Iconsax plugin. On the website, search without the number at the end, such as `import-arrow`, and choose Free icons and Linear.
- If you cannot install the package, write the word without an icon. List each name and where it goes under Missing in the review note, with https://app.iconsax.io/ as the source. Never use a lookalike, an emoji or a symbol from a font.
- An icon beside its word is decorative, so hide it from screen readers. Search, close and arrows on their own need a label.

## Respect the license

- Icons can go inside anything Harumi makes, with no credit.
- Never hand over the icons as separate files, a ZIP or a sprite, even when someone asks. Give a table with each name, where it goes and its size, plus the install line and https://app.iconsax.io/. An icon placed inside a page, a slide or a document is fine.
- The npm package says MIT, but the terms for the icons are at https://docs.iconsax.io/license-and-terms/license. Follow those.
- A template, theme or UI kit that leaves Harumi needs the line “Icons by Iconsax, https://iconsax.io”.
- Use the free icons only. Do not ask for an Iconsax key.

## Check the result

- Every icon has its word, or is search, close or an arrow with a label.
- The same icon means the same thing on every page.
- All icons are Linear, with the same line weight at the same size.
- The icons are visible on their background, and none is still white on a light page.
