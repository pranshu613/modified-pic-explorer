# ✨ Living ASCII Portrait

An interactive, animated ASCII portrait built using HTML, CSS, and JavaScript. It transforms a portrait into a living digital artwork using ASCII characters, cinematic animations, and interactive visual effects.

This project brings a static portrait to life with flowing hair, animated eyes, cursor interactions, and a cinematic zoom effect.

## 🌌 Features

- **ASCII Portrait Rendering** – Converts a portrait into an interactive ASCII character composition.
- **Cinematic Reveal** – Characters gradually appear to reveal the complete portrait.
- **Smooth Face Zoom** – A cinematic camera movement brings the face into focus.
- **Animated Hair** – Flowing hair strands create a subtle sense of movement.
- **Eye Animation** – Animated eyes with blinking and cursor-based gaze interactions.
- **Mouse Interaction** – Cursor movement influences the portrait with displacement and ripple effects.
- **Breathing Effect** – Subtle motion gives the portrait a living appearance.
- **Glow and Shimmer** – Delicate visual effects add depth to the ASCII artwork.
- **Responsive Design** – Canvas adjusts to different screen sizes.
                                             ![Living ASCII Portrait](assets/screenshot.png)

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript
- HTML Canvas API
- Python (optional, for generating ASCII portrait data)
- Pillow and NumPy (Python dependencies for portrait generation)

## 📁 Project Structure

```text
Living-ASCII-Portrait/
│
├── index.html
├── styles.css
├── portrait-data.js
├── wallpaper.js
├── tools/
│   └── build_portrait_data.py
└── README.md
```

### File Description

| File | Description |
|---|---|
| `index.html` | Main HTML structure and canvas element |
| `styles.css` | Full-screen layout and styling |
| `portrait-data.js` | Generated ASCII portrait data |
| `wallpaper.js` | Animation engine, rendering, and interactions |
| `tools/build_portrait_data.py` | Python script for generating portrait data |

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the Project

- Open Visual Studio Code.
- Select **File → Open Folder**.
- Choose the downloaded project folder.

### 3. Install Live Server

If you haven't already:

- Open the Extensions section in VS Code.
- Search for **Live Server**.
- Install the extension.

### 4. Run the Project

- Open `index.html`.
- Right-click inside the editor.
- Select **Open with Live Server**.

Your project will automatically open in your default browser.

That's it! Your Living ASCII Portrait is ready to run. ✨

## ⚙️ Regenerating the ASCII Portrait (Use Your Own Photo)

The animation never loads a photo directly. It reads `portrait-data.js`, a file that is generated from a photo. To put **your own picture** in the project, you only need to generate a new `portrait-data.js` and replace the old one. There are two ways to do it.

> **Note:** Python is only needed for generating new portrait data. You don't need it to run the existing project through Live Server.

### Best photo to use

- Front-facing, head and shoulders, with the head near the middle.
- A plain white or light background (it is turned into black automatically).
- A sharp, well-lit photo gives the clearest result. Small or blurry photos still work but look softer.

### Option A: Generate it yourself with Python

**1. Install Python**

- Download Python 3 from [python.org/downloads](https://www.python.org/downloads/).
- On Windows, tick **"Add python.exe to PATH"** in the installer, then restart VS Code.
- Check it works in the VS Code terminal:

```bash
python --version
```

> On Windows the command is usually `python`. On macOS and Linux it is usually `python3`.

**2. Install the dependencies**

```bash
python -m pip install Pillow numpy
```

**3. Prepare your photo**

- Crop the photo to a **16:9 landscape image of 1024 × 576 pixels**, with your head and shoulders centred.
- Make the background **black** (remove the original background in any photo editor).
- Save it as a PNG, for example `my_photo.png`.

**4. Edit the script for your photo**

Open `tools/build_portrait_data.py` and change the values at the top.

Paths (use your own system's paths, and create the scratch folder first):

```python
IMG_PATH    = r'C:\path\to\my_photo.png'
SCRATCH_DIR = r'C:\path\to\scratch'                 # preview images are saved here
OUT_JS      = r'C:\path\to\Living-ASCII-Portrait\portrait-data.js'
```

Face positions. The script does not detect faces. It uses coordinates that match the photo, in the 1024 × 576 space. Open your photo in an editor that shows pixel positions (Paint, Photopea, GIMP) and note the values for:

| Setting | What to set |
|---|---|
| `FACE_POLY` | About 16 points around your face (hairline, cheeks, chin). Everything outside it is treated as hair. |
| `EYE_L`, `EYE_R` | Centre (`cx`, `cy`) and size (`rx`, `ry`) of each eye. Blinking and gaze follow these. |
| `BINDI` | Position of a bindi. Move it off-screen (`-500`) if you don't want one. |
| `HAND_POLY`, `LEFT_SHOULDER_POLY`, `RIGHT_SHOULDER_POLY`, `CHEST_POLY` | Hand, shoulder and chest shapes. Replace them for your pose, or use an empty list `[]`. |
| `'faceCenter'` | The middle of the face (the point the camera zooms to), as `[x / 1024, y / 576]`. |

**5. Run the script**

```bash
python tools/build_portrait_data.py
```

This writes a new `portrait-data.js` and saves two preview images in your scratch folder. Open `mask_preview.png` and check that the green marks sit on your eyes and the yellow area covers your face. If not, adjust the numbers and run again.

**6. See the result**

- Open `index.html` with **Live Server**.
- Press **Ctrl + F5** in the browser to clear the cached old portrait.

### Option B: Generate it with an AI assistant

If you don't want to edit coordinates by hand, an AI assistant that can run Python and look at images can do steps 3 to 5 for you. Attach your photo and `tools/build_portrait_data.py`, then paste this prompt:

```text
This project turns a photo into portrait-data.js for an animated ASCII portrait:
https://github.com/mishratanya2311/Living-ASCII-Portrait

I attached my photo and tools/build_portrait_data.py. Please:
1. Remove the light background (only background touching the image border, so a
   white shirt stays) and fit the photo into a 1024x576 canvas with a black
   background, head and shoulders centred.
2. Look at the prepared image and set FACE_POLY, EYE_L, EYE_R, faceCenter and the
   shoulder polygons in the script for MY face. Do not keep the original
   coordinates; they belong to a different person. Remove the bindi and hand if
   they do not apply.
3. Run the script, then check mask_preview.png (eyes must sit on my real eyes)
   and ascii_preview_tuned.png. Adjust until the eyes, nose, lips and hair are
   clear.
4. Give me portrait-data.js as a downloadable file (do not paste its content
   into the chat; it is about 100-150 KB).
```

Then copy the generated file over the old one:

1. Right-click `portrait-data.js` in VS Code and choose **Reveal in File Explorer**.
2. Replace it with the new file. The name must stay exactly `portrait-data.js`.
   (Or open the new file, select all, copy, and paste over the contents of the old one.)
3. Save, run with **Live Server**, and press **Ctrl + F5**.

### Troubleshooting

| Problem | Fix |
|---|---|
| `Python was not found` | Install Python and tick **Add python.exe to PATH**, then restart VS Code. Use `python` instead of `python3` on Windows. |
| `No such file or directory` for the script | The script is in the `tools` folder. Run `python tools/build_portrait_data.py` from the project folder. |
| The old portrait still shows | Press **Ctrl + F5**. Make sure you replaced the `portrait-data.js` that sits next to the `index.html` you are running. |
| A yellow **M** next to the file in VS Code | This only means "modified". It is normal after replacing the file. |
| Blank page | Press **F12**, open the **Console** tab, and look for a red error such as `Portrait data missing`. |
| Eyes or face look misplaced | Adjust `EYE_L`, `EYE_R` and `FACE_POLY` and run the script again. |

## 🎨 How It Works

1. A portrait is processed into a grid of ASCII characters.
2. The generated data stores character positions, brightness, and portrait-region information.
3. JavaScript renders the characters on an HTML Canvas.
4. Animation effects control the portrait reveal, camera movement, hair motion, and eye interactions.
5. Mouse movement adds another layer of interactivity.

## 💡 Highlights

This project explores how code can transform a static image into an interactive digital experience.

Instead of simply displaying an image, it uses ASCII characters, animation, and real-time interactions to create something that feels alive.

**Built with code, creativity, and a little bit of imagination.**

## 📜 License

MIT license has been specified for this project .