# How to add or change customers on the website

You only ever touch **two things**: the photos in the `images` folder, and the file `config.json`.
You never need to edit `index.html`.

---

## Step 1 — Prepare the photos

| | Before / After photos | Profile photo (optional) |
|---|---|---|
| Folder | `images/before-after/` | `images/testimonials/` |
| Shape | Tall (portrait), same shape for before and after | Square-ish face photo |
| Size | About 900 pixels wide | About 200 pixels wide |
| File size | Under 400 KB each | Under 100 KB |

Tips:
- Phone photos are often 4 MB or more. That makes the site slow. Shrink them for free at **squoosh.app** before uploading.
- Take the before and after photos from the same distance, with the person standing in the same place. The slider then looks much better.
- Use simple file names with **no spaces**, for example `sara-before.jpg` and `sara-after.jpg`.
- Capital letters matter. `Sara.JPG` and `sara.jpg` are different files on the website.

## Step 2 — Upload the photos (on github.com)

1. Open the website's repository and go into the `images` folder, then `before-after` (or `testimonials`).
2. Click **Add file → Upload files**, drag the photos in.
3. Click **Commit changes**.

## Step 3 — Add the customer in `config.json`

1. Open `config.json` and click the **pencil icon** (Edit).
2. Find the **last** customer block. It ends with `}`.
3. Put a **comma** right after that `}`, press Enter, and paste this new block:

```json
{
  "name": "Sara T.",
  "lost": "8 KG",
  "duration": "3 Months",
  "since": "2025",
  "comment": "Write what the customer said here.",
  "stars": 5,
  "photo": "sara.jpg",
  "before": "sara-before.jpg",
  "after": "sara-after.jpg"
}
```

4. Change the words between the quote marks. Type only the **file name** for photos, not the folder.
5. Click **Commit changes**. The site updates in 1 to 2 minutes. Refresh the page (Ctrl + Shift + R) to see it.

## What each line means

| Line | What to write | Required? |
|---|---|---|
| `name` | Customer name, e.g. `Sara T.` | Yes |
| `lost` | Weight lost, e.g. `8 KG` | No |
| `duration` | How long it took, e.g. `3 Months` | No |
| `since` | Year they joined, e.g. `2025` | No |
| `comment` | What the customer said | No |
| `stars` | 1 to 5 (leave out for 5) | No |
| `photo` | Small profile photo file name | No |
| `before` and `after` | The two photo file names | No |

**Where each customer appears:**
- **Has `before` and `after`** → appears in the Before & After sliders.
- **Has a `comment`** → appears in "What our members say".
- Having both → appears in both places.
- No `photo` → a coloured circle with their first letter is shown instead.

## Removing or hiding a customer

- **Remove completely:** delete their whole block from `{` to `}`. If they were the last one, also delete the comma at the end of the block before them.
- **Hide from the sliders only:** delete the `before` and `after` lines.
- **Hide from testimonials only:** delete the `comment` line.

## The 4 rules that keep the file working

1. **Every block is separated by a comma**, but there is **no comma after the very last block**.
2. **Every line inside a block ends with a comma**, except the last line of that block.
3. Use **straight quote marks** `"` only. Copying from Word or WhatsApp can bring in curly quotes `“ ”`, which break the file.
4. If a comment itself contains a double quote, write it as `\"`. Apostrophes (`'`) are fine.

**Not sure if the file is correct?** Before committing, copy the whole text into **jsonlint.com** and click *Validate JSON*. It will point to the exact line with a problem.

**If the Before & After and testimonial sections show "We couldn't load this section"**, `config.json` has a typo (usually a missing comma). Fix it, or go back to the previous version using the **History** button on the file page.

---

### Extra (optional): fix a cropped face

If someone's head is cut off in a slider card, add this line to their block. It moves the photo's crop point (the first number is left to right, the second is top to bottom):

```json
"focus": "50% 0%"
```

`50% 0%` pins the photo to the top. Try `50% 20%` to move down a bit.
