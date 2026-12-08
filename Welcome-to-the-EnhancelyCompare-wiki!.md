<h1 align="center"><b>EnhancelyCompare - User Manual</b></h1>

**Compare two images with a before/after slider, zoom in down to the pixel, and share the result with a simple link.**

Online application: <https://enhancelycompare.pages.dev>

- Author: Harald de Luca

EnhancelyCompare is a lightweight, intuitive web tool for comparing two images side by side. It enables precise visual analysis through zooming, offers light and dark themes, and runs on PCs as well as smartphones and tablets. I developed it with the help of Google Gemini and then with Claude Sonnet.

---

## Table of Contents

1. [Getting started in 1 minute](#1-getting-started-in-1-minute)
2. [Exploring the screen](#2-exploring-the-screen)
3. [Adding your two images](#3-adding-your-two-images)
4. [Giving a title (automatically translated)](#4-giving-a-title-automatically-translated)
5. [Displaying the comparison](#5-displaying-the-comparison)
6. [Zooming and panning](#6-zooming-and-panning)
7. [The BEFORE image adjustment panel](#7-the-before-image-adjustment-panel)
8. [Fullscreen](#8-fullscreen)
9. [Sharing your comparison](#9-sharing-your-comparison)
10. [History (sidebar)](#10-history-sidebar)
11. [Backing up and restoring your history](#11-backing-up-and-restoring-your-history)
12. [Language and theme](#12-language-and-theme)
13. [Frequently asked questions and troubleshooting](#13-frequently-asked-questions-and-troubleshooting)
14. [Gesture cheat sheet](#14-gesture-cheat-sheet)

---

# ✨ **Features**

## 1. Getting started in 1 minute

1. Open the application in your browser (PC, smartphone, or tablet).

<img src="https://github.com/user-attachments/assets/28d19e27-8caa-4b19-acc7-bbbd2af1cd52" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/e5e91664-99b7-47ae-8b6e-d5dba8e7f469" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/3149e2d4-5548-431b-a8ba-ef0036e2f773" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/261db926-86a6-4e27-a890-13d2b38216af" alt="image" style="max-width: 100%; height: auto;">

2. Click **Browse (BEFORE)** and choose your first image, then **Browse (AFTER)** for the second.
3. Click **Confirm upload**.
4. Drag the white slider in the middle of the image to compare.
5. Click **Copy share link** to send the comparison to someone.

That's it. The rest of this manual details each feature.

> Video: a tutorial shows how to get direct links from image hosts: <https://www.youtube.com/watch?v=KWQblJgHV18>

[↑ Back to Table of Contents](#table-of-contents)

---

## 2. Exploring the screen

| Area | Role |
| --- | --- |
| **Header** (at the top) | Application name (click = return to home), PayPal donation link, language selector, light/dark theme toggle |
| **Sidebar** (on the left, collapsed) | Your comparison history. Open it with the arrow in the middle of the left edge |
| **Creation panel** (at the top of the page) | Titles, import mode selection, BEFORE/AFTER fields, generation and sharing buttons |
| **Comparison area** (in the center) | Both images, the slider, zoom and fullscreen buttons |
| **Footer** | Link to the GitHub wiki, credits, visit counter |

> When you open a **shared link**, only the comparison is displayed: the sidebar, creation panel, and adjustment panel are hidden.

[↑ Back to Table of Contents](#table-of-contents)

---

## 3. Adding your two images

The **Mode** menu in the creation panel offers two ways to add your images.

### Mode 1 - Upload a file (default)

1. Click **Browse (BEFORE)** or **drag and drop** a file onto the button.

<img src="https://github.com/user-attachments/assets/db869eb6-e178-4836-8bf5-54c5c2e1bd68" alt="image" style="max-width: 100%; height: auto;">

2. Do the same for **AFTER**.

<img src="https://github.com/user-attachments/assets/0215d322-a0a4-4ac7-850a-4cbe9395d82f" alt="image" style="max-width: 100%; height: auto;">

3. The file name appears inside a badge. The red **x** cancels the selection. If the name is too long, it is truncated with "...": hover over it (mouse) or tap it (touchscreen) to read it in full.

<img src="https://github.com/user-attachments/assets/0e1e9642-3abe-4c97-8ff9-e5160f2cb4ff" alt="image" style="max-width: 100%; height: auto;">

4. Click **Confirm upload**. The image is compressed to WebP and then uploaded to the ImgBB host. A progress bar appears during compression and during upload to the host.

Good to know:

- Accepted formats: JPEG, PNG, WebP, GIF, AVIF.
- Maximum size per file: **60 MB**. The image is compressed before uploading, turning a large PNG into a much lighter file.
- Both files are not required at the same time: you can upload only one of the two and keep the existing link for the other.
- If the comparison preview does not appear, there is no need to re-upload the files. The links are already created. Simply switch to Mode 2 - Paste links (URL). You will see the direct links. Then just click **Generate view** to display the comparison.

### Mode 2 - Paste links (URL)

If your images are already online, set the menu to **Paste URL links**, then paste a link into each field.

- Use **direct links**, meaning ones that end with the image extension (`.png`, `.jpg`, `.jpeg`, `.webp`, etc.).
- Recommended hosts are shown as logos (Zupimages, Freeimage, Goopics, Imgur, Postimages, ImgBB). Click a logo to open the site, upload your image there, and then copy the direct link.
- **Google Drive** links (public sharing) and **Imgur** pages are also recognized and converted automatically. Without a direct link, the comparison cannot be generated.

Good to know:

You can combine Mode 1 and Mode 2. For example, if you already have an image in WebP format (re-uploading it in WebP can slightly degrade quality because it is already compressed, and recompressing it degrades the image like any lossy format), generate a link from your image host and paste it into the Mode 2 link field, then switch back to Mode 1 and upload your 2nd image. Then confirm the transfer. The reverse also works, because every upload made from Mode 1 populates the image link in Mode 2.

### Swap BEFORE and AFTER

The double-arrow button between the two fields swaps the two images in one click.

No need to start over if the order is wrong: the comparison updates automatically.

<img src="https://github.com/user-attachments/assets/f79d38fc-9ac6-47aa-b4f7-b5afa1170312" alt="image" style="max-width: 100%; height: auto;">

<br>

The comparison is back in the right order.

<img src="https://github.com/user-attachments/assets/95cc1236-1028-4df8-afa5-8e683843982a" alt="image" style="max-width: 100%; height: auto;">

[↑ Back to Table of Contents](#table-of-contents)

---

## 4. Giving a title (automatically translated)

There are five title fields: French, English, German, Italian, Spanish.

- Enter your title in **a single** field: in less than a second, the other four are **automatically translated** (DeepL translation).
- Each viewer sees the title in **their** language.
- Warning: if you edit a field later, the other four are **overwritten** by the new translation, even if you had customized them.
- A single word is sometimes translated poorly: prefer a short phrase.
- Without a title, a default title is displayed ("Image comparison").

[↑ Back to Table of Contents](#table-of-contents)

---

## 5. Displaying the comparison

Click **Generate view** (or **Confirm upload** in file mode). A loading spinner appears, then the comparison is displayed and a new entry is added to the history.

In the comparison area:

- The **Before** label is on the left, **After** on the right.
- **Drag the white circle** (the slider) left or right to reveal either image.
- You can grab it anywhere along its vertical bar, using either a mouse or touch.

Good to know: the BEFORE image is rendered **pixel by pixel** (useful for judging low resolution), while the AFTER image is **smoothed** for a crisp look, even at high zoom.

[↑ Back to Table of Contents](#table-of-contents)

---

## 6. Zooming and panning

Zooming applies to **both images at once**, to compare the exact same area. It ranges from 1x to **40x**.

| Action | PC (mouse) | Smartphone / tablet |
| --- | --- | --- |
| Zoom in / out | Scroll wheel, or **+** and **-** buttons | Two-finger pinch, or **+** and **-** buttons |
| Continuous zoom | Hold down a **+** or **-** button | Hold down a **+** or **-** button |
| Pan | Drag with the left mouse button | Drag with one finger |
| Quick 10x zoom | Double-click a point (double-click again = back to 1x) | Double-tap a point (double-tap again = back to 1x) |
| Reset everything | **Reset view** button (appears when you have zoomed or panned) | same |

- A single click on **+** or **-** zooms by 50%. Held for more than a quarter of a second, zooming becomes continuous and smooth.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

- Quick 10x zoom

<img src="https://github.com/user-attachments/assets/2c318a4b-071e-4ae0-814f-68bff930dc3a"
     alt="image"
     width="100%"
     height="auto">

[↑ Back to Table of Contents](#table-of-contents)

---

## 7. BEFORE image adjustment panel:

When your two images are not perfectly aligned (slightly different framing or size), this panel lets you **align the BEFORE image** to the AFTER image.

**Open**: click the **gear icon** on the right side of the comparison area.

<img src="https://github.com/user-attachments/assets/01ea3a40-eb7b-44e2-a027-8b3288897cec" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

<img src="https://github.com/user-attachments/assets/05275fb8-f642-44ce-a5ff-ddb792df1292" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

Click it again (or elsewhere on the page) to close.

**What is it for?** It is the "Format-agnostic (Omni-format or Poly-format)" mode: it lets you compare images with **different aspect ratios**, for example an original photo and an outpainted version with extra AI-generated content, or a different crop. Four sliders adjust the left image relative to the right one.

### The four adjustments

| Adjustment | Effect | Range |
| --- | --- | --- |
| **Zoom** | Enlarges or shrinks the BEFORE image | -100 to +100 |
| **Opacity** | Makes the BEFORE image transparent (useful for overlaying) | 0 to 100 |
| **Horizontal** | Shifts the BEFORE image left/right | -100 to +100 |
| **Vertical** | Shifts the BEFORE image up/down | -100 to +100 |

- Move the **slider** for each adjustment, or **click the number** to type a precise value. In this field, the small up/down arrows adjust to the nearest hundredth; hold them down for fast scrolling.

<img src="https://github.com/user-attachments/assets/581a8eb8-765b-4f58-bf9b-6417481e3ae9" alt="image" style="max-width: 100%; height: auto;">

- The circular arrow ↺ to the right of an adjustment resets it to zero. **Reset all values** resets everything to zero.
- **Precision tip**: drag the **left edge** of the panel to widen it. The longer the slider, the finer the adjustment. On a smartphone in portrait mode, the labels reappear as soon as the panel is wide enough.

<img src="https://github.com/user-attachments/assets/ca3fc925-4be6-4771-be8b-eb75ea9951d4"
     alt="image"
     width="55%"
     height="auto">

- Your adjustments are **saved automatically** in the history entry, and **included in the share link**.
- The keyboard arrow keys allow for finer adjustment

You can set the values either from windowed

<img src="https://github.com/user-attachments/assets/ffaaf3fb-2741-4afa-877c-12ee4d3cba9e" alt="image" style="max-width: 100%; height: auto;">

Either from the full screen

<img src="https://github.com/user-attachments/assets/571950f5-7a2f-46d0-a123-f6059a91ae44" alt="image" style="max-width: 100%; height: auto;">

Depending on the image, the values will update between full screen and windowed. Logical because in full screen we are on 16:9 and in windowed, it is according to the final ratio of the image on the right.

Also works on smartphones and tablets with support for screen rotation (including full screen).

### Direct adjustment (mouse or touch)

Right below the panel title is a small **lock** (a toggle slider). By default it is **locked**. When you **unlock** it (slider to the left), you can adjust the BEFORE image directly, **only in the area to the left of the slider**:

<img src="https://github.com/user-attachments/assets/3e40cd7f-5c73-4935-a5c6-2b1212a9deb7" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

| Gesture | Effect |
| --- | --- |
| Drag | Moves the BEFORE image |
| Scroll wheel | Zooms the BEFORE image, centered on the pointer |
| Right-click held + vertical movement (PC) | Fine zoom: upward = zoom in, downward = zoom out |
| Two-finger pinch (touch) | Zooms and moves the BEFORE image |

To the right of the slider, zooming and panning remain those of the entire comparison. The lock **automatically resets to "locked"** when you close the panel, to prevent accidental shifts if you forget to lock it again. Hover over the lock to read its state.

[Testing the new lock button.webm](https://github.com/user-attachments/assets/13100ed2-79d8-41e9-ae54-3253d710336c)

Recommended workflow: do a rough alignment with direct adjustment, then refine with the sliders and typed values.

[↑ Back to Table of Contents](#table-of-contents)

---

## 8. Fullscreen

The square button in the bottom-right corner of the comparison area enters (and exits) **fullscreen**. You can also exit with the **Esc** key.

<img src="https://github.com/user-attachments/assets/d758f804-ad58-4d8b-a798-5a4f1ecd4659" alt="image" style="max-width: 100%; height: auto;">

- Zoom and position are preserved during the transition.
- Your adjustment settings are automatically converted to maintain alignment between windowed and fullscreen modes, even if screen aspect ratios differ.
- On a smartphone, you can rotate the screen: the zoomed area stays in place.
- If an open adjustment panel overlaps the button, it moves to the bottom-left corner.

<img src="https://github.com/user-attachments/assets/b2d2bc9b-d45a-48b1-9837-4362d2255c1f"
     alt="image"
     width="50%"
     height="auto">

[↑ Back to Table of Contents](#table-of-contents)

---

## 9. Share your comparison

1. Make sure the BEFORE and AFTER fields are filled in (links or already uploaded files).
2. Click **Copy share link**. The message "Link copied!" confirms the copy.
3. Paste the link into a message, an email, a social network...

The resulting link is **short** (in the form `.../s/abcd1234`) and opens the comparison directly. It includes your images, your titles in all 5 languages, and your adjustment settings. Link previews (Discord, social networks...) display the application thumbnail.

Your recipients:

- see the comparison with the slider, zoom, and fullscreen, in their own language;
- have access neither to your history nor to your creation settings.

> Images must remain online at their URL: if the host deletes them, the link will no longer display them.

[↑ Back to Table of Contents](#table-of-contents)

---

## 10. History (sidebar)

Open the sidebar with the arrow on the left edge. Every generated comparison is saved there **automatically**, **only in your browser**.

<img src="https://github.com/user-attachments/assets/878803cf-55ec-4634-a959-5016b18a0882" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/3936beb0-64fd-4591-b9f3-0562dd21f364" alt="image" style="max-width: 100%; height: auto;">

<br>

### What each card shows

Thumbnail, title (in your language), photo capture date (if present in its EXIF metadata), resolution, format, and file size of each image, creation date (with the label "modified" if you edited it).

### Actions

| Action | How |
| --- | --- |
| **Open** a comparison | Click the card |
| **Pin** (stays at the top of the list) | Hover over the card and click the pin |
| **Duplicate** | Copy icon: creates a copy right below the original |
| **Delete** | Trash icon |
| **Delete all** | Red button at the top of the sidebar (with confirmation) |

<img src="https://github.com/user-attachments/assets/9386456a-8fc9-4747-a4c4-5c038e13aa25" style="max-width: 100%; height: auto;">

<br>

When you click the copy button, the copied card will display the "(copy)" label to distinguish it from the original.

<img src="https://github.com/user-attachments/assets/583165a2-4f8c-41a3-8271-c7fa44a3dce3" style="max-width: 100%; height: auto;">

### Edit mode

Opening a card puts you in **edit mode**: any change to a title, link, or setting is saved directly to that entry. The green **Exit edit mode** button returns you to what you had before, without modifying the entry.

<img src="https://github.com/user-attachments/assets/4850a981-c020-4606-b866-d34d136494d4" alt="image" style="max-width: 100%; height: auto;">

* In this mode, you can edit titles, swap the 2 images, and edit links. Either from Mode 1 or from Mode 2.

### Multi-select and reordering

- **Long press** (about 2 seconds) on a card: activates multi-select. Checkboxes appear.

<img src="https://github.com/user-attachments/assets/4a9dc877-b3b7-4f19-99ea-8742d22764d2" alt="image" style="max-width: 100%; height: auto;">

- Then select one or more entries to export or delete. Example:

<img src="https://github.com/user-attachments/assets/3d218c29-e8fa-46df-91cc-d71033e7217f" alt="image" style="max-width: 100%; height: auto;">

- A small bar offers: **select all**, **delete selection**, **cancel**. The **Export** button then exports only the selection.

<img src="https://github.com/user-attachments/assets/ff6967c0-674e-4fa6-9844-87f6e7194fad" alt="image" style="max-width: 100%; height: auto;">

- **Select all** checks all entries in one click (handy for unchecking a few afterward).

<img src="https://github.com/user-attachments/assets/36af6baf-846b-43d8-a53b-bcaf747aad09" alt="image" style="max-width: 100%; height: auto;">

- The third button simply exits selection mode.

<img src="https://github.com/user-attachments/assets/11623bfa-6467-4f94-bf22-0795c3434a48" style="max-width: 100%; height: auto;">

### Reorganizing history entries

In selection mode, **drag and drop** a card (or an entire selected group) to move it within the list. A dashed outline shows where it will land, and the list scrolls automatically near the edges.

<img src="https://github.com/user-attachments/assets/679bab5c-382e-4c65-b954-22c45f3a0059"
     alt="image"
     width="36%"
     height="auto">

[↑ Back to Table of Contents](#table-of-contents)

---

## 11. Backing up and restoring your history

Your history is stored **in your browser**. It disappears if you clear site data or switch devices. **Export it regularly.**

- **Export**: downloads a file `enhancely-history-YYYY-MM-DD.json` containing your entire history.
- **Import**: select one or more exported `.json` files. New entries are added at the end.
- If an entry already exists (same BEFORE/AFTER images), a dialog offers:
  - **Replace**: the import overwrites the existing entry;
  - **Add a copy**: keeps both, with the copy placed below the original;
  - **Cancel** (or the close button): stops the entire import.
- The **"Apply to entire batch"** toggle turns the buttons into **Replace all** / **Cancel all** so you are no longer prompted.

<img src="https://github.com/user-attachments/assets/dd1bc054-6950-4a29-9125-27cf346285f5" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/cf33c8c4-484b-49dd-8402-6041486f213a" alt="image" style="max-width: 100%; height: auto;">

Tip: exporting/importing is also useful for transferring your history from a PC to a smartphone.

[↑ Back to Table of Contents](#table-of-contents)

---

## 12. Language and theme

- **Language**: flag menu in the header (French, English, German, Italian, Spanish). Your browser's language is selected initially. Scrolling the mouse wheel over the button cycles through the languages.

- **Theme**: **Light mode / Dark mode** button (sun or moon on small screens). Your choice is saved. On your first visit, the theme follows your browser or system, and the interface language follows your browser (English if unavailable).

### Other visual elements

  - Visit counter at the bottom of the page, to the right of the credits (hidden if an ad blocker is enabled).
  - GitHub link to the image comparator documentation, to the left of the credits.

[↑ Back to Table of Contents](#table-of-contents)

---

## 13. 🛠️ Frequently asked questions and troubleshooting

- **"Error: invalid link or large image"**
The link is not direct, the image no longer exists, or the host blocks it. Open the link in a new tab: you should see the image alone, with no surrounding webpage.

- **Uploading a file fails**
Check the format (JPEG, PNG, WebP, GIF, AVIF) and size (60 MB maximum). Try again, or upload the image yourself to an image host and then use URL mode.

- **"Too many requests, try again in a few minutes"**
A rate limit protects the service (around 150 requests every 10 minutes per connection). Wait a few minutes.

- **My history disappeared**
History depends on your browser (cleared site data, private browsing, different browser). Import your latest `.json` backup.

- **The two images don't align well**
Use the adjustment panel (section 7).

- **The shared link no longer displays the images**
The host has likely deleted them. Re-upload them and generate a new link.

- **A very large image (over 100 million pixels) looks less sharp on my phone**
Some devices limit graphics memory: the image is scaled down automatically. On PCs and recent tablets, full resolution is preserved.

- **Are my images private?**
They are publicly hosted on the image host (ImgBB) or whichever host you choose: anyone with the link can view them. Do not upload confidential images. The application does not use cookies.

---

## 📺 Video tutorial

A video walks through the tool step by step: getting **direct links** from supported hosts (Zupimages, Freeimage.host, ImgBB, Postimages, Imgur), editing titles in all five languages, using fullscreen, and generating a share link:

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">

<a href="https://www.youtube.com/watch?v=KWQblJgHV18">

<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Image Comparator Tutorial" width="100%">

[↑ Back to Table of Contents](#table-of-contents)

---

## 14. Gesture cheat sheet

| I want to... | PC | Mobile |
| --- | --- | --- |
| Compare | Drag the white slider | Drag the white slider |
| Zoom | Scroll wheel or **+** / **-** | Pinch or **+** / **-** |
| Quickly zoom to a point | Double-click | Double-tap |
| Pan (when zoomed) | Drag | Drag |
| Realign the BEFORE image | Gear icon > unlock > drag / scroll wheel / right-click | Gear icon > unlock > drag / pinch |
| Fullscreen | Square button or **Esc** to exit | Square button |
| Share | **Copy share link** | same |
| Multi-select | Long press on a card | Long press on a card |

[↑ Back to Table of Contents](#table-of-contents)

---

*EnhancelyCompare - Created by Harald de Luca. Support the project: <https://paypal.me/HaraldDL>*