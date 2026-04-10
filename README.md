
# 📝 Stylus Notepad

A lightweight, browser-based **digital notepad** designed for stylus, touch, and mouse input. This app allows users to draw, write, erase, add backgrounds, and export notes as images or printable PDFs.

---

## 🚀 Features

### ✏️ Drawing Tools

* **Pen Tool**

  * Custom color selection
  * Adjustable brush size
* **Eraser Tool**

  * Smooth pixel-based erasing
  * Works like real erasing (not just white paint)

---

### 📄 Multi-Page Support

* Add unlimited A4-sized pages
* Switch between active pages easily
* Visual highlight for the selected page

---

### 🖼️ Background Support

* Upload custom background images (notes, worksheets, PDFs as images, etc.)
* Two display modes:

  * `Fill Area (cover)`
  * `Fit to Page (contain)`
* Remove background anytime

---

### 🧹 Editing Options

* Clear all drawings from all pages (with confirmation)
* Independent page drawing layers

---

### 💾 Export & Print

* **Save as Image**

  * Exports all pages into a single vertically stacked PNG
* **Print / Save as PDF**

  * Optimized A4 layout
  * Clean print (no UI elements)

---

## 📂 Project Structure

```
stylus-notepad/
│
├── index.html   # Main application file (HTML + CSS + JS)
└── README.md    # Project documentation
```

> This project is fully self-contained in a single HTML file.

---

## 🛠️ How It Works

### Canvas System

* Each page is an **HTML5 `<canvas>`**
* Resolution is fixed to A4:

  ```
  1240 x 1754 pixels
  ```

---

### Drawing Logic

* Uses **Pointer Events API** (works for mouse, touch, stylus)
* Smooth drawing using:

  * `lineCap = round`
  * `lineJoin = round`

---

### Eraser Implementation

* Uses:

  ```js
  ctx.globalCompositeOperation = 'destination-out';
  ```
* This removes pixels instead of drawing over them

---

### Background Handling

* Background images are applied to the **container**, not canvas
* Export merges:

  1. White base
  2. Background image
  3. Drawing layer

---

### Multi-Page Management

* Pages stored in an array:

  ```js
  let pages = [];
  ```
* Each page contains:

  ```js
  {
    container,
    canvas,
    ctx,
    bgUrl,
    bgImageObj,
    bgMode
  }
  ```

---

## 📦 Installation & Usage

### 1. Download / Clone

```bash
git clone https://github.com/chandanraj-03/Online-Drawing-Notebook.git
```

### 2. Run

Just open the file in your browser:

```bash
index.html
```

No server required 🚀

---

## 🧪 Best Use Cases

* Digital note-taking (tablet/stylus)
* Teaching / whiteboard
* Annotating PDFs (converted to images)
* Practice sheets
* Sketching

---

## ⚡ Controls Overview

| Action            | Control      |
| ----------------- | ------------ |
| Add Page          | `+ Add Page` |
| Select Tool       | Pen / Eraser |
| Change Color      | Color Picker |
| Brush Size        | Slider       |
| Upload Background | File Input   |
| Clear Notes       | Clear Button |
| Save              | Save Image   |
| Print             | Print/PDF    |

---

## 🌐 Browser Compatibility

✔ Chrome
✔ Edge
✔ Firefox
✔ Safari

> Best experience on touch devices or stylus-enabled screens

---


## 🔮 Future Improvements

* ✅ Page deletion
* ✅ Zoom & pan
* ✅ Shape tools (line, rectangle, circle)
* ✅ Text tool

---

