---
description: Create a website replica from a short video analysis
---

This workflow guides you through extracting design styles from a video and rebuilding it as a modern web application.

1. **Information Extraction**:
   - Use `ffmpeg` to extract frames from the input video at a regular interval (e.g., 1 frame every 4 seconds).
   - `mkdir -p frames && ffmpeg -i [video_file] -vf "fps=1/4" frames/frame_%03d.png`
   - Use `view_file` to inspect the extracted frames to understand the design details.

2. **Style Analysis**:
   - Analyze the visual cues: color palette (hex codes), typography (serif/sans-serif), layout structure, and UI components.
   - Document these findings in a `style.md` file grouped by:
     - Design Philosophy
     - Color Palette
     - Typography
     - UI/UX Components

3. **Asset Generation**:
   - Based on the frames and analysis, use `generate_image` to create high-quality, high-resolution original assets (hero images, product photos, etc.) that match the aesthetic but avoid copyright issues.
   - Prompt should include keywords like "minimalist", "premium photography", "natural lighting", and specific style names like "Japandi" or "Zen".

4. **Implementation**:
   - Initialize a Vite project: `npx -y create-vite@latest ./ --template vanilla --no-interactive`.
   - Create `index.html` with semantic structure.
   - Implement `style.css` using CSS variables for the color palette and focused design system.
   - Add interactivity in `main.js` (scroll reveals, hover effects, smooth scrolling).

5. **Validation & Refinement**:
   - Use `browser_subagent` to open the local development server (usually `http://localhost:5173`).
   - Take screenshots and compare them with the original video frames.
   - Fix any layout issues or missing assets.

6. **Modernization**:
   - Reorganize files into a clean structure:
     - `src/index.html`
     - `src/css/style.css`
     - `src/js/main.js`
     - `src/assets/images/`
   - Update `package.json` scripts to point to the `src` directory: `"dev": "vite src --host"`.

7. **Version Control**:
   - Initialize git and commit the work: `git init && git add . && git commit -m "feat: complete website replica from video analysis"`.
